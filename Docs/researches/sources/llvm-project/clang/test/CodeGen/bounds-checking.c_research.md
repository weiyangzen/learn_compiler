# Research: sources/llvm-project/clang/test/CodeGen/bounds-checking.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bounds-checking.c`
Purpose: general sanitizer regression suite for array/local-bounds trapping and merge behavior. `f1`..`f9` cover VLA bounds, constant in-bounds/out-of-bounds accesses, `no_sanitize("bounds")`, union flexible-array exemptions, merged vs unmerged traps at `-O3`, and a `va_list`-containing struct address calculation. Integration role: ties frontend instrumentation decisions to exact IR trap placement and sanitizer options. Risk/study note: the RUN lines explicitly distinguish driver defaults from `clang_cc1` defaults for sanitize-merge.
