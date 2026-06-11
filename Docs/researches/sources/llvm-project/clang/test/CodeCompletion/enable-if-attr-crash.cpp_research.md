# Research: sources/llvm-project/clang/test/CodeCompletion/enable-if-attr-crash.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/enable-if-attr-crash.cpp`
Crash regression around completion in the presence of `enable_if` attributes referencing parameters. The file ensures a nearby local variable (`fffffff`) is still suggested while parsing a call to `foo`, despite attribute-instantiated constraints.
