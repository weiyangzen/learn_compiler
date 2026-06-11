# Research: sources/llvm-project/clang/test/CodeGenCXX/alloc-token-builtin.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/alloc-token-builtin.cpp`
- Purpose: Tests frontend lowering of `__builtin_infer_alloc_token`, both as an IR intrinsic with metadata and as a lowered constant token under different compiler modes.
- Key points: `test_builtin_*` covers scalar, pointer, struct-with-pointer, unknown-size, unevaluated, and template-instantiated cases; codegen mode emits `llvm.alloc.token.id.i64(metadata !{...})`, while lowering mode returns concrete IDs. Risks/study notes: important subtleties are metadata classification (`i1 true` for pointer-containing types), preservation of unevaluated operands, and sequencing around expressions like `my_malloc(++x, __builtin_infer_alloc_token(++x))`.
