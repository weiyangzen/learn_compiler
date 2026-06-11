# Research: sources/llvm-project/clang/test/SemaCXX/coroutine-allocs.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/coroutine-allocs.cpp`
Purpose: verifies promise `operator new` selection against coroutine function parameters and inherited ambiguity. `resumable::promise_type::operator new(std::size_t, Allocator&)` is matched against value, lvalue-ref, and rvalue-ref parameter forms, while `const` mismatches fail; `resumable2` checks ambiguous inherited `operator new` lookup. Integration role is parameter-to-allocation-call synthesis in coroutine sema.
