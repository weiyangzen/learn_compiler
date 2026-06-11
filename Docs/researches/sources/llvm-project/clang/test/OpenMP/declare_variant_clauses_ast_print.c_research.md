# Research: sources/llvm-project/clang/test/OpenMP/declare_variant_clauses_ast_print.c

Source group: `group-005848-8e1c4e85fa6e`
Grouped report: `Docs/researches/groups/group-005848-8e1c4e85fa6e_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_variant_clauses_ast_print.c`
- Purpose: AST print/dump coverage for `append_args(interop(...))` on C declarations, including Windows calling-convention handling.
- Important symbols/config: `c_foov/c_foo` and Windows-only `win_foov/win_foo`; `match(construct={dispatch}, device={arch(x86_64)}) append_args(interop(targetsync))`.
- Dependencies/integration: verifies `OMPDeclareVariantAttr` stores variant callee and appended interop kinds; Windows branch ensures `_cdecl` does not disrupt printing/dumping.
- Risks/study notes: focused on clause syntax rather than selection; good reference for how appended interop args are represented in AST.
