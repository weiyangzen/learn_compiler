# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-noexcept-error.cpp

## Purpose
This test verifies that `modernize-use-noexcept` works correctly when clang-tidy is expected to surface a compiler diagnostic.

## Important APIs/Data Structures
The fixture is intentionally invalid code involving `undefined_type`, which triggers a Clang diagnostic rather than a normal modernization fix.

## Control Flow
The `RUN` line uses `%check_clang_tidy -expect-clang-tidy-error`, and `CHECK-MESSAGES` expects an `unknown type name` error.

## Dependencies
It depends on the clang-tidy test harness error-expectation mode and Clang semantic diagnostics.

## Integration Points
The file checks that running the modernize check does not hide or mishandle front-end errors.

## Risks
Without this coverage, check execution might crash, swallow diagnostics, or cause the test harness to treat expected compiler errors as infrastructure failures.

## Test/Build Signals
Passing means the expected Clang diagnostic appears and the harness accepts it as an expected clang-tidy error.
