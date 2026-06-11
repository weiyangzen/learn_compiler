# Research: sources/llvm-project/clang/include/clang-c/CXString.h

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/include/clang-c/CXString.h`
Core string ABI wrapper for libclang results. `CXString` and `CXStringSet` separate borrowed C-string access (`clang_getCString`) from explicit disposal (`clang_disposeString`, `clang_disposeStringSet`), which is crucial for consumer memory safety. Integration role is cross-cutting because most higher-level C APIs return `CXString`.
