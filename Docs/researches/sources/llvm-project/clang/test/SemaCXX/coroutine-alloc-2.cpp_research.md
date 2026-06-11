# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-alloc-2.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-alloc-2.cpp`
Purpose: checks coroutine allocation-failure support when the promise declares `get_return_object_on_allocation_failure()` and a promise-local `operator new(size_t, nothrow_t)`. The only user-visible behavior here is rejection because the allocation function is not usable for the function signature of `f`. Integration role is allocation-hook signature matching under the allocation-failure path.
