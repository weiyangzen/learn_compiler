# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenACC/ACC.td

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenACC/ACC.td`
- Purpose: full OpenACC 3.3 directive/clause specification in TableGen, built on `DirectiveBase.td`.
- Language config: `def OpenACC : DirectiveLanguage` sets namespace `llvm::acc`, directive/clause enum prefixes `ACCD_`/`ACCC_`, bitmask-enum support, and flang base class `AccClause`.
- Clause definitions: extensive `Clause` records describe spellings, flang AST class bindings, optional values, enum-valued clauses like `ACCC_Default`, special parser prefixes (`vector(length: ...)`, `worker(num: ...)`), and default/unknown cases.
- Directive definitions: `Directive` records encode allowed/required/mutually-exclusive clauses, directive association/category, and leaf composition for combined directives like `ACC_KernelsLoop`, `ACC_ParallelLoop`, `ACC_SerialLoop`.
- Versioning: `VersionedClause` is used throughout to constrain clause availability, e.g. some clauses gated at version 32 or 34.
- Integration role: source of truth for generated OpenACC enums/helpers used by LLVM-side consumers and likely clang/flang integration.
- Risks/study notes: comments embed spec references and some semantic constraints; combined directives rely on leaf-construct composition instead of duplicating association logic manually.
