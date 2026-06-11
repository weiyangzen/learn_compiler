# Research: sources/llvm-project/clang/test/Frontend/fixed_point_unary.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/fixed_point_unary.c`
Purpose: exercises unary fixed-point operations: `++`, `--`, unary `-`, unary `+`, and logical `!`. Key coverage includes signed/unsigned and saturated forms, padding-sensitive constants for unsigned types, and lowering to plain arithmetic vs `llvm.{s,u}{add,sub}.sat`; notable risk is unusual representations such as the `poison` expectation for some unsigned `_Fract` increments under signed-padding mode.
