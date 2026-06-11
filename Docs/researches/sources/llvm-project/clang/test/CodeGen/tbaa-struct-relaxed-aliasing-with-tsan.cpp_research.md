# Research: sources/llvm-project/clang/test/CodeGen/tbaa-struct-relaxed-aliasing-with-tsan.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-struct-relaxed-aliasing-with-tsan.cpp`
Purpose: ensures ThreadSanitizer plus `-relaxed-aliasing` does not attach TBAA to copy-generated instructions. `copyStruct` and `copyInt` are simple assignment wrappers, and the check is explicitly `CHECK-NOT: !tbaa`. Risk is misleading alias metadata on instrumented copies.
