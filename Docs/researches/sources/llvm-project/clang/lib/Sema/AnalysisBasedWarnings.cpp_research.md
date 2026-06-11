# Research: sources/llvm-project/clang/lib/Sema/AnalysisBasedWarnings.cpp

Source group: `group-004960-3304d3d994b2`
Grouped report: `Docs/researches/groups/group-004960-3304d3d994b2_research.md`

## `sources/llvm-project/clang/lib/Sema/AnalysisBasedWarnings.cpp`
- Purpose: central dispatcher for Sema warnings driven by inexpensive CFG / libAnalysis passes. It builds `AnalysisDeclContext` / CFGs, selects enabled analyses from diagnostics and language options, runs them per function/block/method, and emits diagnostics or fix-its.
- Important symbols:
  - `UnreachableCodeHandler`, `CheckUnreachable`: wrapper around `reachable_code::FindUnreachableCode`, with suppression for headers, duplicate conditional-value reports, and `[[fallthrough]]`.
  - `LogicalErrorHandler`: CFG callback emitting tautological comparison / bitwise-logic diagnostics, skipping macro-expanded expressions.
  - Recursive / noexcept checks: `checkRecursiveFunction`, `checkThrowInNonThrowingFunc`, `throwEscapes`, `visitReachableThrows`.
  - Fallthrough / missing-return logic: `CheckFallThrough`, `CheckFallThroughForBody`, `CheckFallThroughDiagnostics`, `DiagnoseSwitchLabelsFallthrough`, `FallthroughMapper`.
  - Uninitialized analysis reporting: `ContainsReference`, `SuggestInitializationFixit`, `DiagUninitUse`, `DiagnoseUninitializedUse`, `UninitValsDiagReporter`.
  - ObjC / ARC and callback analyses: `diagnoseRepeatedUseOfWeak`, `CalledOnceInterProceduralData`, `CalledOnceCheckReporter`.
  - Thread-safety / consumed / unsafe-buffer reporters: `ThreadSafetyReporter`, `ConsumedWarningsHandler`, `UnsafeBufferUsageReporter`.
  - TU-level flow: `CallableVisitor`, `LifetimeSafetyTUAnalysis`, `AnalysisBasedWarnings::IssueWarnings(...)`, `PrintStats()`.
- Dependencies and configuration:
  - Pulls in many analyses from `clang/Analysis/Analyses/*` plus CFG, call graph, reachability, thread safety, unsafe buffer usage, consumed-state, and lifetime-safety helpers.
  - Heavily gated by diagnostics and `LangOpts`; many analyses are skipped if warnings are ignored, in dependent contexts, for system headers, or after uncompilable errors.
  - CFG build options are tuned per need: cheap default mode vs `setAllAlwaysAdd()` for analyses needing linearized CFGs.
- Integration role:
  - This is the coordination layer between parser/Sema state (`FunctionScopeInfo`, delayed diagnostics, `Sema`) and reusable analysis libraries.
  - It also preserves interprocedural state for block analyses via `InterProceduralData`, mainly for called-once parameter checking.
  - TU-wide `IssueWarnings(TranslationUnitDecl*)` currently drives unsafe-buffer-usage and optional TU lifetime-safety traversal over callable definitions.
- Risks / tricky behavior:
  - Diagnostic quality depends on CFG shape and heuristics; many branches explicitly suppress false positives in templates, headers, macros, unreachable switch cases, or unbuilt CFGs.
  - `AnalysisDeclContext` options differ across call sites; adding a new analysis can accidentally change CFG cost or semantics.
  - Some logic mutates or relies on registered CFG expressions / delayed diagnostics, so ordering matters.
  - Unsafe buffer and lifetime safety paths are split between per-function and TU-level flows, which is easy to regress when changing feature flags.
- Study notes:
  - Read top-down from `AnalysisBasedWarnings::IssueWarnings(...)`; it shows the real execution order and all gating conditions.
  - Use reporter classes as entry points into each warning family; they encode the user-facing diagnostics.
  - `CheckFallThrough` and `DiagnoseSwitchLabelsFallthrough` are dense but important for CFG reasoning patterns reused elsewhere.
