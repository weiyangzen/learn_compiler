# Research: sources/llvm-project/clang/test/CodeGen/arm64ec-hybrid-patchable.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64ec-hybrid-patchable.c`
Purpose: attribute-semantics test for ARM64EC `hybrid_patchable`. Important symbols are `func`-`func5` plus `static_func`; the file exercises GNU attribute spelling, `__declspec`, and `[[clang::hybrid_patchable]]`, and checks emitted IR attributes plus a warning for internal-linkage use. There are no external dependencies. Integration role: validates parsing, redeclaration handling, linkage rules, and IR attachment for the ARM64EC-specific attribute. Risk/study note: the warning on `static_func` shows the attribute is intentionally ignored without external linkage.
