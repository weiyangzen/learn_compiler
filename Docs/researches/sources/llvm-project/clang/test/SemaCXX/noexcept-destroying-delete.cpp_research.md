# Research: sources/llvm-project/clang/test/SemaCXX/noexcept-destroying-delete.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/noexcept-destroying-delete.cpp`
Targets C++20 destroying delete and `noexcept(delete expr)` computation. `Explicit`, `ThrowingDestroyingDelete`, and polymorphic `A`/`B` verify that delete-expression exception status depends on selected destroying delete for non-virtual cases, but on the virtual destructor path for virtual dispatch. Integration is delete semantic analysis plus exception-spec computation; risk is subtle interaction between destructor and deallocator rules.
