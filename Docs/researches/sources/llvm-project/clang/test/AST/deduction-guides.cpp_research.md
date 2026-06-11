# Research: sources/llvm-project/clang/test/AST/deduction-guides.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/deduction-guides.cpp`
AST-dump regression for generated and explicit deduction guides, especially when constructor parameters use dependent type aliases and inherited aliases. `HasDeductionGuide`, `HasDeductionGuideTypeAlias`, and `Derived` exercise both implicit guide generation and instantiated type-alias substitution; this is good study material for CTAD plumbing.
