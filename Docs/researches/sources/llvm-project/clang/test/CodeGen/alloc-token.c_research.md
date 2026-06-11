# Research: sources/llvm-project/clang/test/CodeGen/alloc-token.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alloc-token.c`
Purpose: baseline alloc-token codegen test for standard malloc-like APIs and attached metadata on allocation calls. Important symbols/config: `aligned_alloc`, `malloc`, `calloc`, `realloc`, `reallocarray`, `memalign`, `valloc`, `pvalloc`, `posix_memalign`, `sink`, and metadata nodes for `"int"`/`"long"`; integration is sanitizer tagging of allocation sites without yet rewriting `posix_memalign`. Risks/study notes: the file documents a current gap (`FIXME: support posix_memalign`), so future work must change this test intentionally.
