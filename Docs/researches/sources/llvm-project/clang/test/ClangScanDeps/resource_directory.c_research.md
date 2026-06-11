# Research: sources/llvm-project/clang/test/ClangScanDeps/resource_directory.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/resource_directory.c`
Tests both resource-dir deduction strategies: deriving from compiler path (`modify-compiler-path`) and invoking the compiler (`invoke-compiler`). The source shown is mostly lit orchestration, but the integration role is important for matching Clang resource headers in scan-generated command lines; risk is platform/path sensitivity.
