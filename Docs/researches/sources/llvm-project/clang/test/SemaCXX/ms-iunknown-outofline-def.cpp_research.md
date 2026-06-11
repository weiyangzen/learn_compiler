# Research: sources/llvm-project/clang/test/SemaCXX/ms-iunknown-outofline-def.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-iunknown-outofline-def.cpp`
- `Purpose / integration`: Same `IUnknown` inheritance rule, but with out-of-line member definition timing.
- `Key points`: `NoError` is declared before `IUnknown::foo()` is defined and remains accepted, while `HasError` declared after the out-of-line definition errors. The integration role is definition-timing sensitivity of the special `IUnknown` handling.
