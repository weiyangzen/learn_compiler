# Research: sources/llvm-project/clang/test/CodeCompletion/if-const.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/if-const.cpp`
C++17/C++23 keyword/pattern completion regression around `if constexpr` and `if consteval`. The test distinguishes normal `if ` from `if !c`, ensuring `constexpr` is only offered where syntactically valid and `consteval` appears only in C++23 with proper pattern snippets.
