# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-array-assign-to-ptr.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-array-assign-to-ptr.cpp`
Purpose: tests fix-it decisions when arrays are assigned to pointer variables. It distinguishes safe-array/safe-pointer, safe-array/unsafe-pointer, unsafe-array/safe-pointer, and unsafe-array/unsafe-pointer, with only some combinations getting declaration rewrites or `.data()` insertions. Integration role is propagation logic: whether hardening the source array or destination pointer is sufficient/possible. Study note: one case is explicitly `FIXME` because both sides are unsafe and coordinated rewriting is not implemented.
