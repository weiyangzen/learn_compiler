# Research: sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMP.h

Source group: `group-006195-1e63deff8a40`
Grouped report: `Docs/researches/groups/group-006195-1e63deff8a40_research.md`

## `sources/llvm-project/llvm/include/llvm/Frontend/OpenMP/OMP.h`
- Purpose: public core header for generated OpenMP enums plus helper declarations for directive/construct classification and a few clause semantics.
- Important symbols:
  - Includes `OMP.h.inc`, which is the generated source of `Directive`, `Clause`, and related metadata APIs.
  - Declares construct helpers: `getLeafConstructs`, `getLeafConstructsOrSelf`, `getLeafOrCompositeConstructs`, `getCompoundConstruct`, `isLeafConstruct`, `isCompositeConstruct`, `isCombinedConstruct`.
  - Inline clause helpers:
    - `canHaveIterator(Clause)`.
    - `isPrivatizingClause(Clause, Version)`.
    - `isDataSharingAttributeClause(Clause, Version)`.
  - Other public APIs: `getOpenMPVersions`, `isPrivatizingConstruct`, `prettifyFunctionName`, `deconstructOpenMPKernelName`.
- Dependencies:
  - Generated OpenMP metadata from `OMP.h.inc`.
  - LLVM support types (`ArrayRef`, `SmallVector`, `StringRef`).
- Integration role:
  - Common semantic entry point used by parsers, decomposition logic, runtime/codegen helpers, and diagnostics.
  - Encapsulates version-aware clause classification in cheap constexpr helpers.
- Risks:
  - Inline helpers hardcode version thresholds for a few clauses; they must track spec evolution and generated metadata.
  - Consumers may assume these helpers are exhaustive, but some semantics still live elsewhere (`ConstructDecompositionT`, generated tables).
- Study notes:
  - This file is mostly API surface; the real directive/clause inventory comes from generated `OMP.h.inc` and source `OMP.td`.
  - `FallbackVersion = 52` signals 5.2 as the default semantic baseline.
