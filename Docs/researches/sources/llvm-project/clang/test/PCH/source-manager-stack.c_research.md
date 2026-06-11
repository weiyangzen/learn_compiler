# Research: sources/llvm-project/clang/test/PCH/source-manager-stack.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/source-manager-stack.c`
Purpose: compares include-stack diagnostics with and without a prefix-header PCH to ensure the source manager presents equivalent note stacks. It intentionally causes `float x;` vs included `int x;` conflict and diffs stderr outputs. The file is marked `XFAIL`, so it documents a known source-manager/PCH mismatch risk.
