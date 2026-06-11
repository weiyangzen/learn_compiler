# Research: sources/llvm-project/clang/test/SemaCXX/type-aware-coroutines.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-aware-coroutines.cpp`
Purpose: tests interaction between type-aware allocators and coroutine promise allocation/deallocation. Important symbols: `resumable`..`resumable5` promise types with various typed `operator new/delete` sets, and coroutine functions `f1`..`f7`. Dependencies/integration: requires `Inputs/std-coroutine.h`, C++26 extension flag suppression, coroutines, exceptions, and aligned allocation; verifies whether a promise’s typed allocator matches the coroutine function signature and whether typed cleanup/delete participates. Risks/study notes: important integration point between a new allocation model and coroutine lowering; mismatch diagnostics explicitly explain when typed operators are ignored.
