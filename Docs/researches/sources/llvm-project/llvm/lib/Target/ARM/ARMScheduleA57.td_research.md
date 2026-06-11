# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleA57.td

Source group: `group-006483-70b0b19d7f61`
Grouped report: `Docs/researches/groups/group-006483-70b0b19d7f61_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleA57.td`
- Purpose: full Cortex-A57 scheduling model, including machine parameters, resource topology, predicate-specialized timing rules, and opcode-to-resource mappings.
- Important symbols: `CortexA57Model`, pipeline resources `A57UnitB/I/M/L/S/X/W/V`, many `InstRW` regex mappings, address-mode predicates, load/store writeback helpers (`A57WrBack*`), and aliases that bind common ARM schedule tokens to A57-specific resources.
- Dependencies: common scheduling abstractions from `ARMSchedule.td` and concrete `A57Write_*` blocks from `ARMScheduleA57WriteRes.td`.
- Integration role: selected by processor entries such as `cortex-a57`; drives machine scheduling, latency heuristics, and cost modeling for scalar, VFP, NEON, crypto, and memory operations.
- Risks: `CompleteModel = 1` is softened by `FullInstRWOverlapCheck = 0`, so completeness is asserted but overlap checking is relaxed; `IsR1P0AndLaterPred` is hardcoded to `FalsePred` in the visible file, so later-revision fast paths are disabled here; large regex-based opcode groupings are powerful but brittle if opcode naming changes.
- Study notes: the file is especially detailed around addressing-mode-dependent memory timings and multi-result/vector load-store instructions, so it is a key reference for backend performance behavior on A57-class cores.
