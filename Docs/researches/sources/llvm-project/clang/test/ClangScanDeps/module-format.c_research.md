# Research: sources/llvm-project/clang/test/ClangScanDeps/module-format.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/module-format.c`
End-to-end test that scanner-generated internal modules are raw ASTs even when the real build outputs object-format PCMs/PCHs under `-gmodules`. It scans/builds PCH and TU flows, then uses `-module-file-info` to distinguish cache artifacts (`raw`) from explicit build outputs (`obj`).
