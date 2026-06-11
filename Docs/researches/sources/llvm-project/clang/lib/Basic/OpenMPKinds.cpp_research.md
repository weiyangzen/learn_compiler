# Research: sources/llvm-project/clang/lib/Basic/OpenMPKinds.cpp

Source group: `group-004851-6bf570b9bea2`
Grouped report: `Docs/researches/groups/group-004851-6bf570b9bea2_research.md`

## `sources/llvm-project/clang/lib/Basic/OpenMPKinds.cpp`
- Purpose: implements OpenMP clause/directive string-to-enum mapping, enum-to-string mapping, and a large set of directive classification predicates. Key symbols: `getOpenMPSimpleClauseType`, `getOpenMPSimpleClauseTypeName`, `isOpenMP*Directive` helpers, `getOpenMPCaptureRegions`, `checkFailClauseParameter`.
- Dependencies/integration: parser/sema use this as the central vocabulary layer for OpenMP syntax and version-gated feature availability; it combines Clang-side `.def` tables with LLVM OpenMP enums. Risks/study notes: many mappings are version-sensitive (`LangOpts.OpenMP`, extensions flags), compound directive behavior is encoded procedurally, and capture-region computation is subtle because standalone and combined constructs differ.
