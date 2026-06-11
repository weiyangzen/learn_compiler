# Research: sources/llvm-project/llvm/include/llvm/Frontend/Directive/DirectiveBase.td

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/Directive/DirectiveBase.td`
- Purpose: TableGen schema for directive languages such as OpenMP/OpenACC, defining the metadata model that downstream `.td` files populate.
- Major schema records: `DirectiveLanguage`, `Versioned`, `Spelling`, `EnumVal`, `Clause`, `VersionedClause`, `Association`, `Category`, `SourceLanguage`, `Directive`.
- Key configuration points: per-language namespace/prefix control, version ranges, default spellings/clauses/directives, enum exposure, bitmask-enum generation, flang/clang class names, clause multiplicity rules, directive associations/categories/language availability.
- Integration role: this is the base meta-language consumed by TableGen backends like `--gen-directive-decl` and `--gen-directive-impl`.
- Dependencies: purely TableGen; no C++ includes except conceptual downstream generation.
- Risks/study notes: `AS_FromLeaves` is special-cased by TableGen rather than becoming a real enum value; comments explicitly constrain overlap among allowed/required clause lists, so authoring higher-level `.td` files must respect those invariants.
