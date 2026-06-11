# Research: sources/llvm-project/clang/test/ClangScanDeps/symlink.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/symlink.cpp`
Baseline non-module symlink dependency test: both the symlink path `Inputs/symlink.h` and real `Inputs/header.h` should appear in dependency output. This documents that plain dependency scanning preserves the inclusion spelling/path rather than collapsing everything to canonical realpaths.
