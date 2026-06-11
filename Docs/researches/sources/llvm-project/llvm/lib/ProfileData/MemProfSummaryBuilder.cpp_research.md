# Research: sources/llvm-project/llvm/lib/ProfileData/MemProfSummaryBuilder.cpp

Source group: `group-006376-db7345d10460`
Grouped report: `Docs/researches/groups/group-006376-db7345d10460_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/MemProfSummaryBuilder.cpp`
- Purpose: accumulates unique MemProf allocation contexts into summary counts and maximum-size statistics.
- Important symbols/configuration: `getSummary`, `addRecord(uint64_t, PortableMemInfoBlock)`, and overloads for `IndexedMemProfRecord` and expanded `MemProfRecord`.
- Dependencies/integration/risks/study notes: depends directly on `getAllocType` from `MemProfCommon` and `computeFullStackId`; risk is that uniqueness is keyed by context ID/full-stack hash, so inconsistent call-stack identity across inputs changes totals, and warm contexts track only max size, not a separate count; study this as the bridge from raw allocation payloads to persisted summary fields.
