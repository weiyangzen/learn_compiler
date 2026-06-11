# Research: sources/llvm-project/clang/test/Sema/builtin-expect-with-probability.cpp

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-expect-with-probability.cpp`
Purpose: general semantic/constexpr test for `__builtin_expect_with_probability`. Important coverage includes constant-folding in CFG and templates (`test_no_warn`, `tempf`, `constf`), template non-type argument use, accepted constexpr floats/ints, rejected runtime or invalid probabilities, and NaN/Inf handling. Integration role: ensures the builtin behaves as a pure constant-preserving wrapper around the first argument while validating the probability operand.
