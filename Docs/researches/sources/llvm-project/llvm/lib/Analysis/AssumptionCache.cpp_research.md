# Research: sources/llvm-project/llvm/lib/Analysis/AssumptionCache.cpp

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/lib/Analysis/AssumptionCache.cpp`
`AssumptionCache` tracks `llvm.assume` calls per function and maps affected values to the assumptions relevant to them, with support for incremental updates and legacy/new PM accessors. Key pieces are scanning/register/unregister flows, `findAffectedValues`, operand-bundle-specific handling like `separate_storage`, `AffectedValueCallbackVH` for deletion/RAUW maintenance, and `AssumptionCacheTracker` for legacy PM caching. Dependencies include `TargetTransformInfo`, `ValueTracking`, pattern matching, command-line verification, and pass infrastructure. Risks/study notes: cache correctness depends on passes keeping it updated, which is why optional verification exists; the affected-value map stores assumption indices, so bundle ordering is semantically relevant.
