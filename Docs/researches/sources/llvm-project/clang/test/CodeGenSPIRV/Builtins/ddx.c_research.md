# Research: sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/ddx.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenSPIRV/Builtins/ddx.c`
- Purpose: builtin-to-intrinsic mapping for SPIR-V `ddx` derivatives.
- Key items: scalar/vector half and float overloads `test_ddx_*`, checks `@llvm.spv.ddx.*`.
- Role/risk/study: straightforward overload coverage by element type and vector width.
