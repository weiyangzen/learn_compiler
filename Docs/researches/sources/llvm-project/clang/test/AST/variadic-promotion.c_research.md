# Research: sources/llvm-project/clang/test/AST/variadic-promotion.c

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/variadic-promotion.c`
AST regression for default argument promotions at a variadic call site. `variadic(3, *f16, f32, f64)` must insert `FloatingCast` to `double` for `__fp16` and `float`, while leaving `double` unchanged; this is a compact check of variadic ABI promotion semantics.
