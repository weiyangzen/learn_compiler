# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LifetimeSafety.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LifetimeSafety.h`
- Purpose: top-level API and orchestration layer for the lifetime-safety analysis pipeline.
- Important symbols:
  - Config/state: `LifetimeSafetyOpts`, `WarningScope`.
  - Diagnostic bridge: abstract `LifetimeSafetySemaHelper` with reporting/suggestion hooks for use-after-scope/return, invalidation, `noescape`, `lifetimebound`, and inferred annotations.
  - Main entry: `runLifetimeSafetyAnalysis`.
  - Internal orchestrator: `LifetimeFactory` for immutable collection factories and `LifetimeSafetyAnalysis` which owns `FactManager`, `LiveOrigins`, `LoanPropagation`, `MovedLoans`.
- Dependencies: AST decls, all internal lifetime analysis headers, `AnalysisDeclContext`, LLVM `PointerUnion`.
- Integration role: bridges analysis and Sema without introducing a library cycle; packages the multi-stage analysis into one callable entry point.
- Risks / subtle points:
  - The large `LifetimeSafetySemaHelper` interface is default-noop; missing overrides silently suppress diagnostics and inferred-attribute actions.
  - `LifetimeFactory` centralizes immutable-collection factories so all states share allocators/canonicalization policy; mixing factories would break structural sharing assumptions.
- Study notes: architecturally important because it explains the dependency boundary: analysis code cannot depend directly on `clangSema`, so reporting is inverted through this interface.
