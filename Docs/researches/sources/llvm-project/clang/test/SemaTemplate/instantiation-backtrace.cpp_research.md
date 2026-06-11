# Research: sources/llvm-project/clang/test/SemaTemplate/instantiation-backtrace.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiation-backtrace.cpp`
Tests template backtrace quality when instantiating undefined templates and substitution failures. The chain `A` <- `B` <- `C` <- `D` <- `E` <- `F`, plus `G` and `PR13365::Deduce`, drives notes for both class instantiation and function template substitution; dependency is `-verify` backtrace output. Study note: this file is mainly about diagnostic stack shape, so line movement or note count changes are high-risk.
