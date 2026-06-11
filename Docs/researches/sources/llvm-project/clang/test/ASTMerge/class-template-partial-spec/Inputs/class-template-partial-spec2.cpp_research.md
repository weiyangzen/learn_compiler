# Research: sources/llvm-project/clang/test/ASTMerge/class-template-partial-spec/Inputs/class-template-partial-spec2.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/class-template-partial-spec/Inputs/class-template-partial-spec2.cpp`
Companion TU with mostly matching templates but strategic divergences: different instantiated variable types (`X1`, `X4`, `Y3`), incompatible field type in `IntTemplateSpec<I, void*>`, and extra instantiations. It is the “destination” side for ODR and partial-specialization matching diagnostics.
