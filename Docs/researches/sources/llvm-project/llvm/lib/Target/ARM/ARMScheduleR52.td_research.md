# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleR52.td

Source group: `group-006485-bda692487d70`
Grouped report: `Docs/researches/groups/group-006485-bda692487d70_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleR52.td`
- Models Cortex-R52 as an 8-stage, in-order, 2-issue core with ALU/MAC/DIV/load-branch/FP resources, plus custom `SchedRead` stages (`ISS`, `EX1`, `EX2`, `F0`-`F2`) to express forwarding points.
- It aliases generic ARM write types to R52-specific latencies, then overrides many opcodes via `InstRW`; notable pieces are variadic load/store-multiple scheduling built from `TII->getNumLDMAddresses(*MI)` predicates and extensive VFP/Neon timing tables.
- This file integrates directly with the ARM `SchedMachineModel` for Cortex-R52; risks are copy-paste sensitivity in the large predicate/regex tables, `CompleteModel = 0`, and nontrivial multi-register modeling that is hard to audit without generated schedules.
