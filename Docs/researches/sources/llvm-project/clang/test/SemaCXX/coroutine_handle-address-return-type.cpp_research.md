# Research: sources/llvm-project/clang/test/SemaCXX/coroutine_handle-address-return-type.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine_handle-address-return-type.cpp`
Purpose: warns when a specialized `std::coroutine_handle<promise_type>::address()` returns something other than `void*`. The file then uses that handle type in an awaitable to ensure specialization participates in coroutine sema without crashing. Integration role is ABI/stdlib contract validation for handle specializations.
