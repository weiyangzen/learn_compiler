# Research: sources/llvm-project/clang/test/ASTMerge/class-template-partial-spec/Inputs/class-template-partial-spec1.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/class-template-partial-spec/Inputs/class-template-partial-spec1.cpp`
Rich partial-specialization source defining `TwoOptionTemplate`, `IntTemplateSpec`, namespace-nested `Parent`, `Child1`, and nested-class-template definitions in `Outer<X>::Inner0`. It deliberately seeds concrete variables whose instantiated types matter across merges, including consistent and inconsistent specializations, value-based NTTP behavior, and nested namespace references.
