# Research: sources/llvm-project/llvm/include/llvm/TableGen/DirectiveEmitter.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/TableGen/DirectiveEmitter.h`
Wrapper layer around directive-language TableGen records, used to query directive/clause metadata in a typed way. Core classes are `DirectiveLanguage`, `Versioned`, `Spelling`, `BaseRecord`, `Directive`, `Clause`, `VersionedClause`, and `EnumVal`, with helpers for naming, spellings, versions, aliases, allowed clauses, and frontend-specific formatting. Integration role is a bridge between `RecordKeeper` data and generated frontend code; risks are assumptions like “first directive language record is the active one” and name/version selection policy encoded in helper methods.
