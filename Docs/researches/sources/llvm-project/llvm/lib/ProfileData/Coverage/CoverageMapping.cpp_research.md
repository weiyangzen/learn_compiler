# Research: sources/llvm-project/llvm/lib/ProfileData/Coverage/CoverageMapping.cpp

Source group: `group-006375-ec2d7184ddd6`
Grouped report: `Docs/researches/groups/group-006375-ec2d7184ddd6_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/Coverage/CoverageMapping.cpp`
Purpose: turns decoded coverage mapping records plus profile counts/bitmaps into queryable `CoverageData`, including branch regions, MC/DC records, file/function/expansion views, and line/segment iteration.

- Important symbols: `CounterExpressionBuilder` canonicalizes/simplifies counter-expression DAGs; `CounterMappingContext::evaluate` and `getMaxCounterID` iteratively evaluate counters without recursion; `MCDCRecord::findIndependencePairs`, `mcdc::TVIdxBuilder`, and `MCDCRecordProcessor` derive executed/not-executed MC/DC test vectors from branch metadata plus runtime bitmap.
- Loading path: `CoverageMapping::loadFunctionRecord` resolves function name prefixes, pulls counts/bitmap from `IndexedInstrProfReader`, handles hash mismatches/unknown functions, and builds a `FunctionRecord` through `CountedRegionEmitter`.
- Region emission: `CountedRegionEmitter` walks `MappingRegions` following expansion nesting, caches evaluated counters, closes `MCDCDecisionRegion` + `MCDCBranchRegion` groups into `MCDCRecord`s, then emits `CountedRegion`s in original mapping order.
- Query/build path: `SegmentBuilder` sorts nested regions, merges identical ranges carefully by region kind, and emits `CoverageSegment`s; `MergeableCoverageData` aggregates per-file/per-function regions, branches, expansions, and MC/DC; `getCoverageForFile`, `getCoverageForFunction`, and `getCoverageForExpansion` are the main public projections.
- Dependencies/integration: consumes `CoverageMappingReader` output and optional `IndexedInstrProfReader` counts/bitmaps; uses object build IDs, VFS/file loading, and LLVM `Error` flow; this is the main bridge from raw profile/mapping data to renderer-facing coverage objects.
- Risks/study notes: version-specific bitmap sizing/indexing (`IsVersion11` for pre-v12 profiles) is easy to get wrong; filename lookups are hash-accelerated but intentionally “imprecise” and need record-side filtering; malformed per-function data is downgraded to warnings in `loadFunctionRecord`, so callers may silently miss regions; counter evaluation and count aggregation use signed/unsigned arithmetic with overflow assumptions not explicitly guarded.
