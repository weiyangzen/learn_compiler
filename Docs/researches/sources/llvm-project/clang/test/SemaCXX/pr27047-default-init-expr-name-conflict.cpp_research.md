# Research: sources/llvm-project/clang/test/SemaCXX/pr27047-default-init-expr-name-conflict.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pr27047-default-init-expr-name-conflict.cpp`
Very small crash regression: a field named the same as its class template (`int A = 0;`) should parse and instantiate cleanly. Integration is name lookup in default member initializers.
