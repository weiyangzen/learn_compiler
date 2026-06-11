# Research: sources/llvm-project/clang/test/SemaCXX/ms-iunknown.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-iunknown.cpp`
- `Purpose / integration`: Broader `IUnknown` / `__interface` inheritance matrix, including namespace-local `IUnknown`, indirect inheritance, multiple inheritance, and when the special allowance stops applying.
- `Key points`: Global `IUnknown` allows certain chains (`IPropertyPageBase`, `PropertyPage`, `PP`), but namespace-local lookalikes or mixed multiple-inheritance structures cause interface-inherit errors. Study note: the rule is syntactic and narrow, not a general “any COM-like base is okay”.
