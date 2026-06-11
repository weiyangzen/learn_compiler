# Research: sources/llvm-project/clang/test/CodeGen/allocs-fns-allocsize.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/allocs-fns-allocsize.c`
Purpose: checks Clang attaches `allocsize` function attributes to declarations of known allocation routines. Important symbols/config: declarations for `malloc/calloc/realloc/aligned_alloc/memalign` and wrapper callers; integration is builtin declaration annotation rather than call-site inference. Risks/study notes: argument indexing differs by API (`malloc` size at 0, `calloc` 0/1, others at 1), so declaration metadata must stay consistent with later object-size/alignment reasoning.
