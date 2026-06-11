# Research: sources/llvm-project/clang/test/Tooling/auto-detect-from-source-parent-of-cwd.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/auto-detect-from-source-parent-of-cwd.cpp`
Purpose: tests compile database autodetection when the source is below the current directory and `PWD` uses a symlinked/alternate path. The invalid token ensures compilation reaches a real diagnostic, and FileCheck verifies the resolved file path. Risks/study: path canonicalization versus logical `PWD`.
