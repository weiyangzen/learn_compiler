# Research: sources/llvm-project/clang/test/SemaCXX/ms-iunknown-inline-def.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-iunknown-inline-def.cpp`
- `Purpose / integration`: Ensures a COM-style `IUnknown` with an inline member definition still blocks `__interface` inheritance.
- `Key points`: `IUnknown::foo()` is defined inline; `__interface HasError : public IUnknown` must error. This pins the rule after inline definition visibility.
