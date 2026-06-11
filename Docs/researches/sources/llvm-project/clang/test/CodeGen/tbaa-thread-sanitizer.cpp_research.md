# Research: sources/llvm-project/clang/test/CodeGen/tbaa-thread-sanitizer.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-thread-sanitizer.cpp`
Purpose: smoke test that relaxed aliasing with ThreadSanitizer does not crash and emits no TBAA in a constructor/temporary scenario. `equal_range` constructs `pair(iterator())`, forcing reference-like object setup. Risk is TSan/TBAA interaction during temporary materialization.
