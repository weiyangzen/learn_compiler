# Research: sources/llvm-project/clang/test/Modules/Inputs/PR31469/textual.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR31469/textual.h`
Defines libc++-like inline namespace `A::__1` with `allocator`, `list`, `__list_iterator`, `__list_imp`, and `f(list<_Tp>)`. Role is textual-header shadowing/inline-namespace merge regression. Risk/study: friend declarations inside `__list_iterator` are subtle.
