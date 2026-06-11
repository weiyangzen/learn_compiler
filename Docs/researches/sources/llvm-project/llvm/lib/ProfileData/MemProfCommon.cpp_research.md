# Research: sources/llvm-project/llvm/lib/ProfileData/MemProfCommon.cpp

Source group: `group-006376-db7345d10460`
Grouped report: `Docs/researches/groups/group-006376-db7345d10460_research.md`

## `sources/llvm-project/llvm/lib/ProfileData/MemProfCommon.cpp`
- Purpose: shared MemProf heuristics for hot/cold classification and stable full-stack hashing.
- Important symbols/configuration: hidden `cl::opt` thresholds for cold lifetime-access density, cold average lifetime, hot minimum average density, `MemProfUseHotHints`, `getAllocType`, and `computeFullStackId`.
- Dependencies/integration/risks/study notes: used by summary builders and MemProf consumers; depends on `BLAKE3` and `HashBuilder`; risk is semantic sensitivity to runtime-configurable thresholds and the density scaling-by-100 convention; study alongside `MemProfSummaryBuilder.cpp`.
