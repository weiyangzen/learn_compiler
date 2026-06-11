# Research: sources/llvm-project/clang/test/CodeGenCoroutines/coro-alloc.cpp

Source group: `group-005798-7c9f5022d8ed`
Grouped report: `Docs/researches/groups/group-005798-7c9f5022d8ed_research.md`

## `sources/llvm-project/clang/test/CodeGenCoroutines/coro-alloc.cpp`
- Purpose: broad allocation/deallocation codegen matrix for coroutines.
- Key items: custom `std::coroutine_traits` specializations for tags such as `global_new_delete_tag`, `promise_new_tag`, `promise_matching_placement_new_tag`, `promise_delete_tag`, `promise_on_alloc_failure_tag`; checks `llvm.coro.id/alloc/begin/free`, sized delete, promise-local delete, nothrow allocation, and matching placement-new with copied arguments.
- Role/risk/study: this is a core semantic coverage file for promise-scoped allocation rules; most interesting cases are global placement-new exclusion, nothrow path generation for `get_return_object_on_allocation_failure`, and correct operator delete choice when multiple overloads exist.
