# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LiveVariables.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LiveVariables.h`
- Purpose: declares Clang source-CFG live-variable analysis as a `ManagedAnalysis`, exposing block-level and statement-level liveness queries plus debug dumping.
- Important symbols: `LiveVariables::LivenessValues` stores immutable sets of live `Expr`, `VarDecl`, and `BindingDecl`; `Observer` supports per-statement callbacks during `runOnAllBlocks`; `computeLiveness(..., killAtAssign)` is the core factory, with `RelaxedLiveVariables` flipping that policy.
- Dependencies/integration: depends on `AnalysisDeclContext`, CFG types, AST decl/expr types, and LLVM `ImmutableSet`; acquired lazily through `AnalysisDeclContext::getAnalysis`.
- Risks/study notes: the API is intentionally opaque via `void *impl`; `isLive(const Stmt*, ...)` only works when statement-level data has been recorded and only for block-level expressions; the `killAtAssign` switch materially changes semantics and is the main knob to track.
