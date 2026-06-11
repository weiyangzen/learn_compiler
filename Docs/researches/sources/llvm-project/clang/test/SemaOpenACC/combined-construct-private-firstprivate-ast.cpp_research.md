# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-private-firstprivate-ast.cpp

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-private-firstprivate-ast.cpp`
Purpose: AST dump coverage for `private` and `firstprivate` together on combined loops. Important symbols/config: globals, `PointerParam[Global]`, array sections, template `TemplUses<NTTP,T,U>`, repeated clause spellings, and instantiation checks. Dependencies/integration: validates clause ordering, multiple clause nodes on one directive, and NTTP substitution in both `private` and `firstprivate` ASTs. Risks/study notes: useful side-by-side reference for how structurally similar data clauses are represented differently only by clause kind.
