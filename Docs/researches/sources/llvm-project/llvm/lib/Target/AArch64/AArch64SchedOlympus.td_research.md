# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedOlympus.td

Source group: `group-006418-6c33edde8bc5`
Grouped report: `Docs/researches/groups/group-006418-6c33edde8bc5_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SchedOlympus.td`
- **Purpose:** Defines a complete LLVM AArch64 scheduling model for NVIDIA Olympus, covering scalar, FP/ASIMD, crypto, SVE, FP8, and BF16 instruction timing/resource usage.
- **Important symbols/configuration:** `OlympusModel` sets a 10-wide machine, 320-entry ROB, 4-cycle optimistic loads, 10-cycle branch mispredicts, and marks some values as borrowed from Neoverse V2 or Cortex-A57 when Olympus docs are silent. `OlympusRCU` assumes retire width equals dispatch width. Port model is explicit (`OlympusUnitB/S/M/L/SA/D/V*/F`) with aggregate groups like `OlympusUnitI`, `OlympusUnitV0123`, and `OlympusUnitV`.
- **Dependencies/integration:** Depends on generic AArch64 scheduling classes plus shared predicates from `AArch64SchedPredicates.td` and `AArch64SchedPredNeoverse.td` (`NeoverseNoLSL`, `NeoversePdIsPg`, `NeoverseZeroMove`). Integration is via a very large set of `SchedWriteRes`, `SchedWriteVariant`, `SchedAlias`, and `InstRW` bindings that map opcode regexes/instruction defs to Olympus resources.
- **Notable mechanics:** Uses many reusable generic write types by latency/uop-count (`OlympusWrite_*`), special predicate-controlled variants (`OlympusWrite_ShiftI`, `OlympusWrite_Extr`, `OlympusWrite_IncDec`), explicit forwarding models (`OlympusWr_*`/`OlympusRd_*`), and `ReleaseAtCycles` to model multi-pumped or long-occupancy pipes. The fake `OlympusUnitF` resource is a throughput hack for flag-setting integer ops.
- **Risks/study notes:** The file is exhaustive but regex-heavy, so omissions/overlaps are easy to introduce. Several comments flag assumptions rather than measured data, especially copied defaults and the commit-width assumption. For study, start with `OlympusModel`, then `ProcResource` groups, then predicate variants, then the instruction-class sections (`3.2` onward) to see how opcode families are assigned.
