# Research: sources/llvm-project/clang/test/ClangScanDeps/headerwithdirname.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/headerwithdirname.cpp`
Regression for an include target whose name collides with a directory component. The TU includes `<foodir>`, and scan-deps should report the actual `Inputs/foodir` file dependency rather than confusing it with `foodir/` search directories.
