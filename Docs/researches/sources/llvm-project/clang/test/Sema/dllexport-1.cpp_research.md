# Research: sources/llvm-project/clang/test/Sema/dllexport-1.cpp

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/dllexport-1.cpp`
C++/MS-extensions test for `__declspec(dllexport)` on `const` variables, including namespace and anonymous-namespace placement. The only runtime symbols are the various `x` definitions, but the real dependency is target triple: Linux should warn unsupported, Windows/MSVC should accept. ABI relevance is export marking and linkage visibility.
