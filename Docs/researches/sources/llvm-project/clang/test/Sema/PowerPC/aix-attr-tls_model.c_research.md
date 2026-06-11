# Research: sources/llvm-project/clang/test/Sema/PowerPC/aix-attr-tls_model.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/aix-attr-tls_model.c`
Purpose: confirms AIX supports `tls_model` and accepts the named models on `__thread` variables. Important symbols are repeated declarations of `y` with `global-dynamic`, `local-dynamic`, `initial-exec`, and `local-exec`. Role: attribute-availability smoke test.
