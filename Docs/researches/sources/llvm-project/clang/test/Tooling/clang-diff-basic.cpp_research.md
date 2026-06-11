# Research: sources/llvm-project/clang/test/Tooling/clang-diff-basic.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Tooling/clang-diff-basic.cpp`
Purpose: match/update/move/delete regression for `clang-diff` against `Inputs/clang-diff-basic-src.cpp`. The destination file intentionally renames namespaces/functions/vars and edits literals/control flow so FileCheck can assert mapping behavior. Risks/study: canonical type matching, node moves, and update detection.
