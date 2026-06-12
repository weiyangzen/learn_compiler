# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/comparesf2new_test.c

## Purpose
This newer single-precision comparison test validates compiler-rt's `*sf2` helpers over raw IEEE-754 32-bit encodings.

## Important APIs/Data Structures
It declares the relation helpers `__eqsf2`, `__nesf2`, `__gesf2`, `__gtsf2`, `__lesf2`, `__ltsf2`, optional `__cmpsf2`, and `__unordsf2`. `enum Result` stores the intended relation category, and `fromRep32()` converts raw `uint32_t` patterns to `float`.

## Control Flow
`main()` OR-accumulates the results of many `test__comparesf2()` calls. The wrapper converts operands, invokes all helpers, and checks helper-specific predicates for less-than, greater-than, equal, and unordered cases. `__cmpsf2` is included only for `__ELF__`.

## Dependencies
The file depends on `int_lib.h`, `<inttypes.h>`, `<stdio.h>`, `fp_test.h`, and lit feature `librt_has_comparesf2`.

## Integration Points
The test links `%librt` and exercises compiler-rt's exported single-precision comparison helpers. It is representation-oriented, making it useful for exact boundary and NaN payload coverage.

## Risks
Object-format conditionals mean `__cmpsf2` coverage is absent outside ELF. The explicit case list is extensive but still hand-maintained source text, so additions need care to preserve expected relation categories.

## Test/Build Signals
Failures print the source line, helper name, raw operand encodings, actual result, and expected predicate. The final process status is the accumulated failure flag.
