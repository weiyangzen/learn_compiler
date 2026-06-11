# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-from-named-module.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-from-named-module.cpp`
Checks integration between named C++ modules (`A`, `B`) and Clang header modules (`root`) under driver-generated compile commands. The key study point is that named-module inputs preserve canonical module build commands for the shared Clang module and do not generate extra internal scanning PCMs.
