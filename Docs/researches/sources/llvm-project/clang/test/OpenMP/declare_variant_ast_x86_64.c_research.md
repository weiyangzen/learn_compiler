# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_ast_x86_64.c

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_ast_x86_64.c`
- Purpose: AST-dump smoke test that `begin declare variant match(device={arch(x86_64)})` annotates enclosed declarations.
- Important symbols/config: single `bar(void)` inside the region; dump expects `FunctionDecl ... [device={arch(x86_64)}]`.
- Dependencies/integration: minimal parser/AST attribute attachment check.
- Risks/study notes: tiny but useful when arch-selector attribute plumbing changes.
