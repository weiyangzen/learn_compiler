# Research: sources/llvm-project/clang/test/SemaCXX/nothrow-as-noexcept-ctor.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/nothrow-as-noexcept-ctor.cpp`
Verifies `__attribute__((nothrow))` and `noexcept` are treated compatibly on defaulted constructors in C++14. `Base`/`Derived` pairs cover both directions of spelling. Integration is exception-spec synthesis for special members.
