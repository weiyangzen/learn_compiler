# Research: sources/llvm-project/clang/test/CodeGenDirectX/Builtins/dot2add.c

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenDirectX/Builtins/dot2add.c`
- Purpose: tests lowering of DirectX builtin `__builtin_dx_dot2add`.
- Key items: `_Float16`-based `half2`, `test_dot2add`, check for scalar extraction then `@llvm.dx.dot2add`.
- Role/risk/study: ABI/tooling relevance is explicit intrinsic signature selection from vector frontend syntax.
