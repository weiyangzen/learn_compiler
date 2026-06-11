# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-alloc-4.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-alloc-4.cpp`
Purpose: tests aligned coroutine allocation under `-fcoro-aligned-allocation`. Important symbols are `task` through `task6`, covering precedence of promise-local non-aligned versus global aligned `operator new`, explicit promise-local aligned forms, compiler-declared fallback aligned allocation, and the nothrow aligned form required when `get_return_object_on_allocation_failure()` exists. Integration role is allocator selection and warning quality for alignment-sensitive coroutine lowering.
