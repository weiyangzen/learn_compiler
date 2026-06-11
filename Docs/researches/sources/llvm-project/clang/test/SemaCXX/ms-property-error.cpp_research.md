# Research: sources/llvm-project/clang/test/SemaCXX/ms-property-error.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-property-error.cpp`
- `Purpose / integration`: Negative test suite for `__declspec(property)` array-like accessors with wrong getter/setter arity and bad assignment result types.
- `Key points`: `S` and templated `St<T>` define indexed properties `x` and `y`; uses intentionally supply too few/many indices or assign incompatible results. Study note: property lowering must produce normal function-call diagnostics with sensible argument counts.
