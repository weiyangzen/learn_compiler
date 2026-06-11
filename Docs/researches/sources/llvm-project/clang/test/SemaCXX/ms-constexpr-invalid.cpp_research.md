# Research: sources/llvm-project/clang/test/SemaCXX/ms-constexpr-invalid.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-constexpr-invalid.cpp`
- `Purpose / integration`: Negative coverage for `[[msvc::constexpr]]`, including invalid attribute placement, incompatibility with `constexpr`/`consteval`, unsupported constructs, and constant-evaluation failures.
- `Key points`: Rejects attribute on already-constexpr/consteval functions and non-functions, on virtual-base constructors, and on statements that are not function defs / return statements; mixed valid/invalid recursive examples show where constant evaluation still fails. Good study file for the exact current support boundary of this extension.
