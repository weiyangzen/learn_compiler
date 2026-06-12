# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/comparedf2new_test.c

## Purpose
This newer double-precision comparison test validates compiler-rt's `*df2` helpers using raw IEEE-754 bit patterns and relation categories.

## Important APIs/Data Structures
It declares `__eqdf2`, `__nedf2`, `__gedf2`, `__gtdf2`, `__ledf2`, `__ltdf2`, `__cmpdf2`, and `__unorddf2`. `enum Result` classifies each pair as less-than, greater-than, equal, or unordered. `fromRep64()` from `fp_test.h` converts `uint64_t` encodings to `double`.

## Control Flow
`main()` accumulates a `status` bit by OR-ing many `test__comparedf2(rep_a, rep_b, expected)` calls. The test wrapper converts bit patterns, calls every relation helper, and uses a switch on `enum Result` to check sign/range expectations. `__cmpdf2` is tested only under `__ELF__`.

## Dependencies
Dependencies include `int_lib.h`, `<inttypes.h>`, `<stdio.h>`, `fp_test.h`, and lit feature `librt_has_comparedf2`.

## Integration Points
The file links with `%librt` and targets both individual relation helpers and the ELF-only aggregate compare helper. It integrates with compiler-rt's floating-point representation helpers for exact bit-pattern coverage.

## Risks
The case list is large and explicit, so readability is lower than generated property tests. Non-ELF formats skip `__cmpdf2`, meaning coverage differs by object format. The expected unordered behavior is encoded in helper-specific inequalities, not a single numeric convention.

## Test/Build Signals
Failures print the source line, helper name, raw operand encodings, actual result, and textual expectation. A nonzero accumulated `status` becomes the process exit code.
