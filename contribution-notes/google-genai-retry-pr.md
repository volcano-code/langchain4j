## Issue

Addresses retry stacking in item 1 of #6866; does not close the whole issue.

## Change

SDK retries currently run inside LangChain4j retries, so `maxRetries(0)` can still retry and nonzero budgets can multiply attempts.

- Reuse the decision model's no-SDK-retry policy for chat (sync/async), embedding, image, text-to-speech and token counting.
- Disable SDK retries at request level for batch submissions (inline/file) when LangChain4j creates the client. Management operations retain SDK retries and error handling.
- Preserve supplied SDK clients and explicit chat request-level overrides.
- Document operation-level budgets and configuration choices; add 98 real-HTTP regression cases.

Batch overrides are submission-only: [SDK 2.8.0 cancel](https://github.com/googleapis/java-genai/blob/v2.8.0/src/main/java/com/google/genai/Batches.java#L2529-L2537) does not read the final response body, so an outer retry wrapper cannot replace its SDK retries. Tests verify 503-then-success cancellation still retries.

No public API signatures or dependencies change. Retry behavior for built-in clients is intentionally corrected. The SDK 2.8.0 timeout changes on main are preserved.

## Validation

[Final validation](https://github.com/volcano-code/langchain4j/actions/runs/48165100305) passed all three jobs. The tested tree differs from the PR branch only by its validation workflow.

| Scope | JDK 17 | JDK 21 |
| --- | --- | --- |
| Google GenAI | 563 passed | 563 passed |
| Core | 2,226 passed; 6 skipped | 2,228 passed; 4 skipped |
| Main | 2,766 passed; 19 skipped | 2,766 passed; 19 skipped |
| Spotless | Passed | Passed |

The 563 Google GenAI tests include 41 model and 57 batch regression cases. All focused runs have zero failures/errors.

JDK 25 full reactor passed:
`./mvnw -B -ntp -U -DembeddingsSkipDownload -T2 clean test`

[Negative control](https://github.com/volcano-code/langchain4j/actions/runs/48162974483): both JDKs compiled the original production code with the regression, then confirmed exactly one expected assertion failure: `maxRetries(0)` sent 2 requests instead of 1. The final commit fixes that run's remaining formatting failures.

Real-provider integration tests and optional GPU/model-inference profiles were not run. Upstream ONNX-download suppression and default GPU-module test skips are retained. The SDK's handling of final cancellation errors is unchanged.

## General checklist

- [ ] No breaking changes (API, behaviour): APIs are unchanged; retry behavior is deliberately corrected above.
- [x] Tests added, covering positive and negative cases.
- [ ] All unit and integration tests in the changed module: unit tests passed; provider ITs were not run.
- [ ] All unit and integration tests in core/main: unit tests passed; ITs were not run.
- [x] Documentation updated.
- [ ] Example repository / Spring Boot starter updates: not applicable.

## Checklist for adding new maven module

Not applicable.

## Checklist for adding new embedding store integration

Not applicable.

## Checklist for changing existing embedding store integration

Not applicable.
