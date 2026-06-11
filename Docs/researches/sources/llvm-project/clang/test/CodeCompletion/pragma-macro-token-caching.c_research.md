# Research: sources/llvm-project/clang/test/CodeCompletion/pragma-macro-token-caching.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/pragma-macro-token-caching.c`
Regression for token caching around `_Pragma` inside macros. After expanding `Outer(__extension__({ _Pragma(...) }))`, completion should still see local variable `param`, including in a variant where `_Pragma` is ill-formed, so the focus is lexer/token-cache resilience.
