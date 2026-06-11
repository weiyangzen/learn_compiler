# Research: sources/llvm-project/clang/test/CodeCompletion/source-loc-zero.cpp

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/source-loc-zero.cpp`
Purpose: regression for rejecting invalid 0-based completion coordinates. Key config is two failing `-code-completion-at` invocations with line `0` and column `0`, plus checked diagnostic text; integration is command-line validation in cc1; study note is Clang’s completion locations are strictly 1-based.
