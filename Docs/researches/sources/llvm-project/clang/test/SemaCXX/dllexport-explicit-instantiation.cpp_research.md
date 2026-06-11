# Research: sources/llvm-project/clang/test/SemaCXX/dllexport-explicit-instantiation.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dllexport-explicit-instantiation.cpp`
Purpose: tests warnings around `__declspec(dllexport)` on explicit instantiation declarations/definitions, with distinct MSVC vs MinGW behavior. Symbols are template `S<T>` and explicit instantiations for `short/int/long`; config toggles `-Wdllexport-explicit-instantiation`. Integration role: diagnostic-policy test for platform-specific dllexport rules; risk is target-dependent warning drift.
