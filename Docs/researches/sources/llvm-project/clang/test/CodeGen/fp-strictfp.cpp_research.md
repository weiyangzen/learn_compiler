# Research: sources/llvm-project/clang/test/CodeGen/fp-strictfp.cpp

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/fp-strictfp.cpp`
Purpose: opposite-side regression: with unsupported strict/rounding behavior on this target, Clang should warn and still emit normal `fmul`/`fadd` IR. The only symbol is `fp_precise_1`, and the test also validates diagnostic expectations via `-verify`. Dependencies are MIPS64 triple behavior without experimental strict mode and frontend warning emission. Study note: this pairs with `fp-strictfp-exp.cpp` to bracket supported versus unsupported constrained-intrinsic paths.
