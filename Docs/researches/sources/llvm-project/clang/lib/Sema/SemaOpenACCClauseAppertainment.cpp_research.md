# Research: sources/llvm-project/clang/lib/Sema/SemaOpenACCClauseAppertainment.cpp

Source group: `group-004977-dc6438578184`
Grouped report: `Docs/researches/groups/group-004977-dc6438578184_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaOpenACCClauseAppertainment.cpp`

- Purpose: directive-to-clause appertainment and requirement checking for OpenACC, sourced from generated backend tables in `llvm/Frontend/OpenACC/ACC.inc`.
- Important symbols:
  - `AccClauseSet`: lightweight 64-bit enum-set for `OpenACCClauseKind`.
  - `LLVMClauseLists` / `LLVMDirectiveClauseRelationships`: hold allowed, allowed-once, mutually exclusive, and required clause sets per directive.
  - `getListsForDirective`: table lookup by `OpenACCDirectiveKind`.
  - `dealiasClauseKind`: normalizes clause aliases using `OpenACCClauses.def`.
  - `DiagnoseRequiredClauses`, `DiagnoseAllowedOnceClauses`, `DiagnoseExclusiveClauses`, `DiagnoseAllowedClauses`: exported `SemaOpenACC` checks used before clause construction and after directive parsing.
- Dependencies/configuration:
  - Generated data comes from `ACC.inc` via `GEN_CLANG_DIRECTIVE_CLAUSE_SETS` and `GEN_CLANG_DIRECTIVE_CLAUSE_MAP`.
  - Assumes `OpenACCClauseKind::Invalid < 64`; enforced by `static_assert`, so enum growth past 63 real values requires representation changes.
- Integration role:
  - Provides the generic policy layer used by `SemaOpenACCClause.cpp` before clause-specific semantic logic runs.
  - Keeps Clang’s front-end clause legality aligned with backend-generated directive metadata instead of hand-maintained switch trees.
- Risks:
  - The table-driven legality layer and the hand-written semantic layer in `SemaOpenACCClause.cpp` can diverge if one is updated without the other.
  - `Allowed` / `AllowedOnce` / `AllowedExclusive` / `Required` are checked separately; clause legality bugs may hide in category placement inside generated tables.
  - `DiagnoseRequiredClauses` has a dead `return true;` after an earlier `return Diag(...)`; harmless but worth noticing.
- Study notes:
  - This file is small but foundational: understand it before reading clause-specific validation.
  - Alias normalization matters for duplicate/exclusive checks; otherwise deprecated or alternate spellings would evade policy enforcement.
  - `getListOfClauses` is only for user-facing diagnostics, but it reveals how required-clause sets are presented.
