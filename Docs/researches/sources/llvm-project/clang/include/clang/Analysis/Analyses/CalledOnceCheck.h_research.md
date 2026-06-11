# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/CalledOnceCheck.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/CalledOnceCheck.h`
- Purpose: interface for analysis enforcing that function-like parameters are invoked exactly once.
- Important symbols:
  - `NeverCalledReason` enum class classifies missing-call paths.
  - `CalledOnceCheckHandler` callback interface for reporting double-calls, never-called cases, capture-related cases, and block guarantees.
  - `checkCalledOnceParameters(AnalysisDeclContext&, CalledOnceCheckHandler&, bool CheckConventionalParameters)`.
- Dependencies: forward declarations only (`AnalysisDeclContext`, CFG-related AST nodes).
- Integration role: checker front-end API; concrete consumers implement `CalledOnceCheckHandler` to translate findings into diagnostics or other reporting.
- Risks / subtle points:
  - Several callbacks are no-op default implementations, so forgetting to override yields silent suppression.
  - The API distinguishes “called directly” vs “used otherwise” and “completion handler” vs ordinary parameter; those dimensions matter for diagnostics policy.
- Study notes: the header is diagnostic-contract heavy. The analysis algorithm is elsewhere; here the important thing is what evidence it can emit.
