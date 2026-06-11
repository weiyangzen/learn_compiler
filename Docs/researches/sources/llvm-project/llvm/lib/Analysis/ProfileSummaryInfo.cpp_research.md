# Research: sources/llvm-project/llvm/lib/Analysis/ProfileSummaryInfo.cpp

Source group: `group-006259-c119277c971c`
Grouped report: `Docs/researches/groups/group-006259-c119277c971c_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ProfileSummaryInfo.cpp`
- Purpose: provides module-level access to profile summary metadata and hot/cold threshold logic for PGO and sample PGO.
- Important symbols/config: CLI flags `-partial-profile`, `-scale-partial-sample-profile-working-set-size`, `-partial-sample-profile-working-set-size-scale-factor`; methods `refresh`, `computeThresholds`, `computeThreshold`, `getProfileCount`, `isHotCount`, `isColdCount`, `isHotCallSite`, `isColdCallSite`, `hasPartialSampleProfile`.
- Dependencies: `ProfileSummaryInfo.h`, `BlockFrequencyInfo`, `ProfileSummary`, `ProfileCommon`, command-line support, `std::optional`.
- Integration role: bridges raw profile summary metadata on `Module` to easy predicates consumed by inlining and remark infrastructure. It also exposes working-set-size heuristics and legacy/new-PM wrapper/printer passes.
- Risks/study notes: threshold computation adjusts equal hot/cold thresholds to avoid overlapping classification. Sample PGO paths prefer instruction metadata over BFI; missing callsite metadata can make sampled callers’ calls appear cold by heuristic. Partial-sample working-set scaling materially changes “large/huge” classification.
