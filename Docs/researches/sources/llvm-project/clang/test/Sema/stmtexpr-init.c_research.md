# Research: sources/llvm-project/clang/test/Sema/stmtexpr-init.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/stmtexpr-init.c`
Statement-expression initialization rules. It rejects statement expressions at file scope, allows them for automatic locals, and rejects them for static local initializers because those require compile-time constants. This is a clean scope/constant-init distinction test.
