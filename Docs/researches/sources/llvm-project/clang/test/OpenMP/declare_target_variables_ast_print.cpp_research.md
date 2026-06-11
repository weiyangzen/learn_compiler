# Research: sources/llvm-project/clang/test/OpenMP/declare_target_variables_ast_print.cpp

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_target_variables_ast_print.cpp`
- Purpose: AST-printer regression for how declare-target status is reconstructed around variables and dependent initializers.
- Important symbols/config: a web of globals/pointers (`variable`, `variable2`, `var2`, `ptr1`, `arrptr`, `obj2`, `S1`) inside block-form and list-form `declare target`; `CHECK` expects each relevant declaration to print bracketed by its own pragma pair.
- Dependencies/integration: ensures AST serialization/printing preserves implicit declare-target propagation through referenced initializers.
- Risks/study notes: not codegen-facing; valuable for debugging AST ownership and pragma attachment, especially when a declaration becomes declare-target indirectly.
