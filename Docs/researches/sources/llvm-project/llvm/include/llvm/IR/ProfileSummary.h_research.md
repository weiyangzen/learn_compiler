# Research: sources/llvm-project/llvm/include/llvm/IR/ProfileSummary.h

Source group: `group-006217-cf55b0af0d9f`
Grouped report: `Docs/researches/groups/group-006217-cf55b0af0d9f_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/ProfileSummary.h`

Purpose: data structure describing aggregate profile statistics and percentile cutoffs for instrumentation or sample profiles.

Important symbols/configuration:
- `ProfileSummaryEntry` stores `(Cutoff, MinCount, NumCounts)` for one percentile bucket.
- `ProfileSummary::Kind` distinguishes `PSK_Instr`, `PSK_CSInstr`, and `PSK_Sample`.
- Main stored aggregates: `TotalCount`, `MaxCount`, `MaxInternalCount`, `MaxFunctionCount`, `NumCounts`, `NumFunctions`.
- Partial-profile state is explicit via `Partial` and `PartialProfileRatio`.
- Export/import boundary: `getMD(LLVMContext&, ...)` and static `getFromMD(Metadata *MD)`.
- Presentation helpers: `printSummary` and `printDetailedSummary`.
- `Scale = 1000000` suggests percentage-like fields are encoded in fixed-point millionths.

Dependencies:
- Metadata/LLVMContext interfaces are forward-declared here; implementation is elsewhere.
- Uses STL `vector` for `SummaryEntryVector`.

Integration role:
- This is the in-memory representation behind profile summary metadata attached to modules and used by profile-guided heuristics.
- It provides a serialization boundary to IR metadata and a printable summary form for diagnostics.

Risks:
- `PartialProfileRatio` is only meaningful when `Partial` is true; `setPartialProfileRatio` asserts that invariant.
- This header exposes getters and metadata conversion but not validation rules; correctness depends on producer/consumer agreement in implementation.
- The summary semantics depend on `Kind`; counts mean different things for instrumentation vs sample profiles.

Study notes:
- The core model is percentile-to-threshold mapping rather than raw histograms.
- For downstream users, the most important fields are profile kind, aggregate maxima, and detailed summary entries.
