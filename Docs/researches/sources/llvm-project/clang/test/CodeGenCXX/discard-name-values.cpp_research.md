# Research: sources/llvm-project/clang/test/CodeGenCXX/discard-name-values.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/discard-name-values.cpp`
Purpose: checks IR readability toggle `-discard-value-names` changes SSA/block naming without changing control flow. Important symbol is `test(bool)` and `branch()`, with `CHECK` and `DISCARDVALUE` prefixes comparing named vs numbered labels/values. Integration role: tooling-facing IR output stability test.
