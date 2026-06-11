# Research: sources/llvm-project/clang/test/AST/cfi-unchecked-callee.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/cfi-unchecked-callee.cpp`
Checks that `__attribute__((cfi_unchecked_callee))` survives from declaration to later definition and appears identically on both `FunctionDecl`s in the redeclaration chain. This is redecl-attribute propagation coverage.
