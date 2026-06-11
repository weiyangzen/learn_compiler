# Research: sources/llvm-project/clang/test/Sema/builtin-expect-with-probability-avr.cpp

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-expect-with-probability-avr.cpp`
Purpose: AVR-mode validation for `__builtin_expect_with_probability`. It checks valid constants, out-of-range probabilities, non-constant expressions, wrong types, NaN/Inf rejection, and near-boundary floating-point cases. Integration role: same semantic contract as generic mode, but on a target lacking some other constexpr features this still must behave consistently.
