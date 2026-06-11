# Research: sources/llvm-project/llvm/include/llvm/CAS/BuiltinCASContext.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/CAS/BuiltinCASContext.h`
- Purpose: concrete `CASContext` for LLVM’s built-in CAS using BLAKE3-based identifiers.
- Key symbols: `HasherT`, `HashType`, `BuiltinCASContext`, schema identifier string `llvm.cas.builtin.v2[BLAKE3]`, `getDefaultContext`, and ID parse/print helpers.
- Integration/risk/study: comments flag future configurability as a missing design point; hash schema identifier is the cross-instance equality gate for `CASID`.
