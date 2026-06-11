# Research: sources/llvm-project/clang/test/Sema/dllexport-2.cpp

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/dllexport-2.cpp`
C++ test for exporting `const` variables without initializers and with typedef indirection. `j`, `j2`, and `j3` check external-linkage requirements plus C++ const default-initialization errors; integration role is attribute + language-rule interaction. Risk: dual-platform expectations (unsupported-warning vs MSVC-specific linkage error).
