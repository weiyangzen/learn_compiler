# Research: sources/llvm-project/clang/test/CodeGen/fp-strictfp-exp.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-strictfp-exp.cpp`
Purpose: ensures `-fexperimental-strict-floating-point` forces constrained intrinsics on a target/triple where support exists. The single symbol `fp_precise_1` must lower `a * b + c` to `llvm.experimental.constrained.fmul` followed by constrained `fadd`. Dependencies are MIPS64 triple selection, strict exception/rounding command-line flags, and constrained intrinsic emission. Integration role is a minimal “strict path enabled” canary; risk is silent fallback to ordinary FP ops.
