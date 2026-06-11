# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMP.td

Source group: `group-006195-1e63deff8a40`
Grouped report: `Docs/researches/groups/group-006195-1e63deff8a40_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMP.td`
- Purpose: TableGen source of truth for OpenMP language metadata: clause spellings, directive spellings, allowed/required/exclusive clauses, version gating, language gating, leaf decomposition, and category/association metadata.
- Important symbols/configuration:
  - `def OpenMP : DirectiveLanguage` configures namespace/prefixes and generation behavior.
  - Clause definitions specify spellings and frontend bindings (`clangClass`, `flangClass`), plus flags like `isImplicit`, `isValueOptional`, `isValueList`, default enum values.
  - Enum-valued clauses encode allowed values via `EnumVal` plus `allowedClauseValues`.
  - Directive definitions specify:
    - spelling variants and version ranges,
    - clause legality (`allowedClauses`, `allowedOnceClauses`, `requiredClauses`, `allowedExclusiveClauses`),
    - `association`, `category`, and `languages`,
    - `leafConstructs` for compound directives.
- Dependencies:
  - Includes `DirectiveBase.td`; generated outputs feed `OMP.h.inc`, likely parser tables, legality tables, and name lookup support.
- Integration role:
  - Primary metadata contract for all higher-level OpenMP frontend code in this subset.
  - Compound directives listed here directly drive `getLeafConstructsOrSelf`, which `ConstructDecompositionT` consumes.
  - Language filtering here explains C/Fortran divergence in accepted spellings and constructs.
- Risks:
  - Large manual metadata surface; subtle errors in allowed-clause sets or version ranges will propagate widely.
  - Comments show a few known debt items/TODOs and compatibility hacks, e.g. `reverse_offload` gated to version `99`.
  - Frontend semantic code can drift from this metadata if special cases are re-encoded elsewhere.
- Study notes:
  - Read this as declarative schema, not algorithmic code.
  - For any directive/clause question, this file is the first place to verify spelling, version, language, and leaf structure.
