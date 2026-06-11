# Research: sources/llvm-project/clang/test/Refactor/source-loc-zero.cpp

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Refactor/source-loc-zero.cpp`
Purpose: verifies `clang-refactor` rejects source selections using 0 for line or column, for both range start and end. Important checks are the exact `-selection` format diagnostic messages. Integration role: input-validation test for command parsing. Study note: tied to regression `#139375`.
