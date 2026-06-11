# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64PfmCounters.td

Source group: `group-006407-b136207115c3`
Grouped report: `Docs/researches/groups/group-006407-b136207115c3_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64PfmCounters.td`
- Purpose: TableGen description of AArch64 hardware performance-monitoring counters exposed through LLVM’s generic `PfmCounter`/`ProcPfmCounters` framework.
- Important symbols: `CpuCyclesPfmCounter` binds the counter name `"CYCLES"`. `DefaultPfmCounters` sets `CycleCounter = CpuCyclesPfmCounter`. `PfmCountersDefaultBinding` makes that set the backend default.
- Dependencies: Relies on TableGen classes defined elsewhere (`PfmCounter`, `ProcPfmCounters`, `PfmCountersDefaultBinding`).
- Integration role: Supplies target metadata used by generated backend tables; this file is minimal and only establishes the default cycle counter.
- Risks: Extremely sparse; if a target needs more counters or alternate defaults, this file alone does not provide them.
- Study notes: Good anchor for how AArch64 plugs into LLVM’s perf-counter metadata, but not enough by itself to understand consumer code.
