# Research: sources/llvm-project/clang/test/CodeGenCXX/no-opt-volatile-memcpy.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/no-opt-volatile-memcpy.cpp`
Purpose: checks aggregate assignments involving volatile subobjects stay as volatile `llvm.memcpy` and are not optimized into field stores. Key symbols are `s`, global `gs`, wrapper `s1`, derived `d`, and functions `foo/fee/gorf`. Dependencies/integration: volatile semantics in aggregate copy lowering. Risks/study notes: important because volatile member presence taints whole-aggregate copy strategy.
