# Research: sources/llvm-project/clang/test/SemaCXX/microsoft-template-shadow.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/microsoft-template-shadow.cpp`
- `Purpose / integration`: Microsoft-extension warning test for template-parameter shadowing.
- `Key points`: `Outmost<T>::Inner<T>` intentionally reuses `T` and expects `-Wmicrosoft-template-shadow`. Small file, but it pins a Microsoft-specific diagnostic policy.
