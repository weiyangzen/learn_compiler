# Research: sources/llvm-project/clang/test/CXX/class/class.mfct/p1-cxx20.cpp

Source group: `group-005091-a23cde9996d7`
Grouped report: `Docs/researches/groups/group-005091-a23cde9996d7_research.md`

## `sources/llvm-project/clang/test/CXX/class/class.mfct/p1-cxx20.cpp`
Purpose: validates linkage / inline-ness / module ownership of class member functions in plain TU, header-unit, and C++20 module contexts. Symbols/config: uses `split-file`, three synthetic files, `-ast-dump`, and `FileCheck` prefixes `CHECK-NM/HU/MOD` to inspect `CXXRecordDecl` / `CXXMethodDecl` properties for `X/Y/A/Z/Inline/Constexpr/Consteval/GlobalModule`. Integration/risk/study: this ties parser+Sema+AST serialization of modules together; study the differences between `external-linkage`, `module-linkage`, `implicit-inline`, and `in M.<global>` / `M.<implicit global>`.
