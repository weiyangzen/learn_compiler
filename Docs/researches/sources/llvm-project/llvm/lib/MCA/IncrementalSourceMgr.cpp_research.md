# Research: sources/llvm-project/llvm/lib/MCA/IncrementalSourceMgr.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/IncrementalSourceMgr.cpp`
- Purpose: maintains a recyclable staged instruction source and simple cache statistics.
- Important symbols: `clear`, `updateNext`, debug-only `printStatistic`.
- Dependencies/integration: owns `Staging`, `InstStorage`, `TotalCounter`, `EOS`, and optional `InstFreedCB`; used by incremental/front-end source feeding.
- Risks/study notes: `updateNext()` resets and optionally returns instructions to a recycler callback after popping from `Staging`. `printStatistic()` assumes `TotalCounter` reflects issued instructions, and reports an error if the accounting goes backward.
