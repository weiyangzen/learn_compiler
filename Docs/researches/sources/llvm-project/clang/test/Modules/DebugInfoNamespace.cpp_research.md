# Research: sources/llvm-project/clang/test/Modules/DebugInfoNamespace.cpp

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/DebugInfoNamespace.cpp`
Checks module-scoped namespace/type debug info: imported `N::B` should appear under module `B` and namespace `N`. Symbols `using namespace N; B b;`. Risk/study: debug-scope ownership after module import is the focus.
