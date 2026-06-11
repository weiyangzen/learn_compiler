# Research: sources/llvm-project/clang/test/Format/access-modifiers.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Format/access-modifiers.cpp`
Purpose: clang-format regression for `EmptyLineBeforeAccessModifier` modes. Symbols/config: `LogicalBlock` then `Never`, structs `foo1/bar1/foo2/bar2/foo3/bar3`. Deps/integration: `clang-format` line-range formatting. Risks/study: access-modifier blank-line policy is style-sensitive and easy to regress.
