# Research: sources/llvm-project/clang/test/ClangScanDeps/relative_directory.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/relative_directory.cpp`
Another path-resolution baseline, this time using a compilation database whose `directory` points to the workspace root and source files live under `Inputs`. The test cares that relative include dependencies appear correctly for both TUs, with optional Darwin SDK noise, and is mostly about `directory` semantics rather than scanning logic.
