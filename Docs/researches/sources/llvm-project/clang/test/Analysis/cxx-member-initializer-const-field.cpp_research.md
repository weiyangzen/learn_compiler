# Research: sources/llvm-project/clang/test/Analysis/cxx-member-initializer-const-field.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-member-initializer-const-field.cpp`
Regression for constant-field initialization reasoning. It proves default member initializers on `const` fields do not force those default values when constructors, aggregates, arithmetic initializers, or static members establish something else; it also documents rare false negatives for non-aggregate cases.
