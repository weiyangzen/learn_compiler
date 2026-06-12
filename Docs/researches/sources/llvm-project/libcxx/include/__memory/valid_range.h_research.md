# Research: sources/llvm-project/libcxx/include/__memory/valid_range.h

## Purpose

Provides internal range-validity checks and compiler assumptions for contiguous ranges used by algorithms that can benefit from vectorization and stronger diagnostics.

## Important APIs/data structures

Defines `__is_valid_range(const T*, const T*)` and `__assume_valid_range(Iter&&, Sent&&)`. The first detects definitely invalid pointer ordering; the second emits internal assertions and Clang assumptions for contiguous iterator/sentinel pairs.

## Control flow

At constant evaluation, pointer ordering must be a builtin constant and ordered. At runtime, the check tests that `last` is not less than `first`. For supported Clang versions and contiguous matching iterator/sentinel types, `__assume_valid_range` asserts validity and then assumes dereferenceability and alignment for the range endpoints outside constant evaluation.

## Dependencies

Depends on comparison helpers, assertions, iterator traits, `assume_aligned`, pointer conversion, constant-evaluation traits, and contiguous iterator detection.

## Integration points

Algorithms can call this helper before loops so the compiler may vectorize code paths after early exits while still preserving debug-mode validation.

## Risks

Assumptions must never be emitted for ranges that are not actually valid; otherwise undefined behavior can be amplified by optimizer decisions. The helper must also avoid invalid pointer comparisons during constant evaluation and support non-contiguous iterators as a no-op.

## Test/build signals

Build signals include algorithm tests under modern Clang, constant-evaluation tests, and debug assertion coverage. Runtime signals are no sanitizer regressions and preserved behavior for invalid ranges except where debug assertions intentionally fire.
