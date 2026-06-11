# Research: sources/llvm-project/llvm/include/llvm/Transforms/IPO/SampleProfileMatcher.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/IPO/SampleProfileMatcher.h`
- Purpose: fuzzy/stale-profile matcher that maps current IR locations/functions to sample-profile entries and reports mismatch/recovery statistics.
- Important symbols: `SampleProfileMatcher`, `AnchorList`, `AnchorMap`, `MatchState`, location maps in `FuncMappings`, `FuncCallsiteMatchStates`, caches for function/profile matches, `FuncToProfileNameMap`.
- Dependencies/integration: tied to `SampleProfileReader`, `LazyCallGraph`, optional `PseudoProbeManager`, `ThinOrFullLTOPhase`, and sample-loader symbol/name maps.
- Risks/study notes: this is stateful reconciliation logic, not just lookup. It tracks both per-callsite staleness and call-graph-based recovery of missing functions. The distinction between initial and final match states is the key concept to study.
