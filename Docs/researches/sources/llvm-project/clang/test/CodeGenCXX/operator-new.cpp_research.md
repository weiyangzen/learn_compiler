# Research: sources/llvm-project/clang/test/CodeGenCXX/operator-new.cpp

Source group: `group-005792-b49292ce8be9`
Grouped report: `Docs/researches/groups/group-005792-b49292ce8be9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/operator-new.cpp`
Purpose: validates operator `new` call attributes and array-size overflow handling. Important symbols: `teste`, `f1`, `f2`; checks cover `_Znwj`/`_Znaj` declarations, `llvm.umul.with.overflow`, saturation to `-1`, and difference between sane and non-sane operator-new assumptions. Dependencies/integration: two runs toggle `-fno-assume-sane-operator-new`; risks/study notes: ABI-visible `nonnull`/`noalias` assumptions on allocation functions are the main concern.
