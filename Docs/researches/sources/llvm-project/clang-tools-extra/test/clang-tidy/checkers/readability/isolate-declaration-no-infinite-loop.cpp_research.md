# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/isolate-declaration-no-infinite-loop.cpp

## Purpose
Regression test ensuring `readability-isolate-declaration` does not loop forever or repeatedly reprocess a malformed/edge declaration case during check-and-fix execution.

## Important APIs/Data Structures
Uses a minimal `main` with a grouped declaration and the `%check_clang_tidy -expect-clang-tidy-error` harness option. There are no project APIs or includes.

## Control Flow
The test intentionally drives clang-tidy through an error-tolerant path, expecting the normal multiple-declaration warning while allowing an underlying clang-tidy error condition.

## Dependencies
Depends on the clang-tidy lit wrapper's `-expect-clang-tidy-error` mode and the isolate-declaration check.

## Integration Points
Protects the check's interaction with the test harness and diagnostic recovery paths, rather than ordinary successful rewrite behavior.

## Risks
Without this test, a source-range or fix application bug could cause repeated transformations or hangs in malformed code. The risk is tool stability, not just diagnostic accuracy.

## Test/Build Signals
Passing means the run terminates, reports the expected warning, and accepts the expected clang-tidy error without hanging.
