# Research: sources/llvm-project/clang/test/CodeCompletion/ignore-ns-level-decls.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/ignore-ns-level-decls.cpp`
Tests `-no-code-completion-ns-level-decls`. Normal completion after `ns::` should show `bar`, `baz`, and `func`; with the flag, namespace-level decls are suppressed, making this a completion-filter configuration check.
