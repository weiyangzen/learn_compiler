# Research: sources/llvm-project/llvm/lib/MCA/Support.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/Support.cpp`
- Purpose: shared utilities for resource masks, fractional release timing, and throughput estimation.
- Important symbols: `ReleaseAtCycles::operator+=`, `computeProcResourceMasks`, debug `dumpProcResourceMasks`, `computeBlockRThroughput`.
- Dependencies/integration: resource mask layout underpins `InstrBuilder` and `ResourceManager`; throughput helper is for analysis/reporting.
- Risks/study notes: resource masks assign unique bits first to units then to groups, with groups OR-ing member bits plus their own tag bit. Many other files assume this exact encoding.
