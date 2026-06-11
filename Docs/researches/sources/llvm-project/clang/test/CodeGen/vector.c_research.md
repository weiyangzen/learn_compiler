# Research: sources/llvm-project/clang/test/CodeGen/vector.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/vector.c`
Purpose: mixed vector-codegen smoke test covering zero init, ext-vector globals, indexed vector access, MMX/SSE intrinsics, extract builtins, and lax scalar-vs-vector comparisons. Symbols `__v4hi`, `vec4`, `test1`-`test4`, `test_epi8`, `test_epi16`, and `lax_vector_compare1/2`; risk is nonstandard vector semantics regressing under optimization.
