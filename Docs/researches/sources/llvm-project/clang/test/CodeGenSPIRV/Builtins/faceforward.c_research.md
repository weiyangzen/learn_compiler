# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/faceforward.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/faceforward.c`
- Purpose: tests SPIR-V `faceforward` lowering across half/float scalar and vector forms.
- Key items: `test_faceforward_half*`, `test_faceforward_float*`, checks `@llvm.spv.faceforward.*`.
- Role/risk/study: broad type matrix; good example of how Clang picks intrinsic overload names.
