# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-aligned-alloc.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-aligned-alloc.cpp`
- Purpose: exercises coroutine allocation/deallocation selection when `-fcoro-aligned-allocation` is enabled.
- Key items: `task`..`task8` promise types vary `operator new/delete` overload sets, `get_return_object_on_allocation_failure`, and aligned forms using `std::align_val_t`; checks target `llvm.coro.size`, `llvm.coro.align`, `_Znwm...align_val_t...`, and matching deletes.
- Role/risk/study: this is a selector test for Clang’s coroutine lowering, especially overload ranking between global aligned allocation and promise-local operators; subtle risk is regressions in overload resolution when both aligned and placement-like coroutine parameters exist.
