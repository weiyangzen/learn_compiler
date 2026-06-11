# Research: sources/llvm-project/llvm/lib/MCA/CustomBehaviour.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/CustomBehaviour.cpp`
- Purpose: provides default no-op implementations for extension points around hazards, views, and per-instruction instrumentation.
- Important symbols: `CustomBehaviour::checkCustomHazard` returns `0` by default; `getStartViews`/`getPostInstrInfoViews`/`getEndViews` return empty vectors; `LatencyInstrument::DESC_NAME = "LATENCY"`.
- Dependencies/integration: `InstrumentManager` recognizes only the latency instrument when `EnableInstruments` is set, can override all `InstrDesc::Writes[*].Latency`, and leaves scheduling class selection unchanged via `getSchedClassID`.
- Risks/study notes: `customize()` rewrites every write latency uniformly and updates `MaxLatency`; comment notes missing subset-write customization. `createInstruments(const MCInst&)` is stubbed to empty, so actual per-instruction instrument discovery must live elsewhere.
