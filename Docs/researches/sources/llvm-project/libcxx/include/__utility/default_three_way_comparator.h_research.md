# Research: sources/llvm-project/libcxx/include/__utility/default_three_way_comparator.h

## Purpose
Defines an internal adapter that produces an integer three-way comparison result for arithmetic types and spaceship-capable types.

## Important APIs/Data Structures
`__default_three_way_comparator<LHS, RHS>` has specializations returning -1, 0, or 1; `__has_default_three_way_comparator` detects availability.

## Control Flow
Arithmetic specialization compares with `<` and `>`. C++20 builtin-gated specialization invokes `<=>` and maps the ordering category to an integer sign.

## Dependencies
Uses `enable_if`, `is_arithmetic`, `integral_constant`, and compiler builtin feature tests.

## Integration Points
Used by `lazy_synth_three_way_comparator` to optimize synthesized comparisons for algorithms.

## Risks
The detection idiom uses `sizeof` on the comparator specialization and depends on incomplete-primary behavior. Ordering categories must be comparable to zero.

## Test/Build Signals
Compile/runtime tests should cover arithmetic comparisons, custom spaceship types, unsupported types, and builtin-gated availability.
