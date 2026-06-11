# Research: sources/llvm-project/clang/test/CodeCompletion/end-of-ident-macro.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/end-of-ident-macro.cpp`
Tests macro completion when the cursor is at the start, middle, or end of an identifier. `FUNC`, `FUNCTOR`, and `FUNCTION` must all remain visible, so this is mostly a token-boundary regression for macro names.
