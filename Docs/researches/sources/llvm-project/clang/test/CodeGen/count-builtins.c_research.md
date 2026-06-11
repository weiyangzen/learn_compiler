# Research: sources/llvm-project/clang/test/CodeGen/count-builtins.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/count-builtins.c`
- Purpose: ensures count/bit-scan builtins lower to the expected LLVM intrinsics by operand width.
- Important symbols/configuration: globals `leading`, `trailing`, `pop`; functions `test_i16`, `test_i32`, `test_i64`; builtins `__builtin_clz[s][ll]`, `ctz[s][ll]`, `popcount[ll]`.
- Dependencies/integration/risk/study notes: directly covers mapping to `llvm.ctlz`, `llvm.cttz`, and `llvm.ctpop`; note that `test_i64(float P)` intentionally passes a `float`, relying on implicit conversion before builtin lowering.
