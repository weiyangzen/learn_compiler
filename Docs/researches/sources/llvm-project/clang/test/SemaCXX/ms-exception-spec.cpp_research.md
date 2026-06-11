# Research: sources/llvm-project/clang/test/SemaCXX/ms-exception-spec.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-exception-spec.cpp`
- `Purpose / integration`: MS-compatibility-mode diagnostics for dynamic exception specifications and mismatched declarations.
- `Key points`: C++17 mode still errors on `throw(...)` / `throw(S)` despite MS compatibility; `PR28080` and `FooPtr` check warnings for incomplete exception types and mismatched exception specs on explicit specializations/constructors. Study note: this shows where Clang does not emulate MSVC leniency.
