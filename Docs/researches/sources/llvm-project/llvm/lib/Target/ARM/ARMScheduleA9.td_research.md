# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleA9.td

Source group: `group-006484-853d3cd1fda5`
Grouped report: `Docs/researches/groups/group-006484-853d3cd1fda5_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMScheduleA9.td`
- Purpose: defines Cortex-A9 scheduling in two layers: a legacy itinerary model and a richer per-operand machine model intended for `MachineScheduler`.
- Important symbols/configuration: functional units `A9_Issue0/1`, `A9_ALU0/1`, `A9_AGU`, `A9_NPipe`, `A9_DRegsVFP`, `A9_DRegsN`; bypass `A9_LdBypass`; `CortexA9Model` with `IssueWidth = 2`, `MicroOpBufferSize = 56`, `LoadLatency = 2`, `MispredictPenalty = 8`, `CompleteModel = 0`, `FullInstRWOverlapCheck = 0`.
- Dependencies: uses itinerary IDs (`IIC_*`), generic ARM `Write*`/`Read*` sched classes, and extensive TableGen scheduling features: `ProcResource`, `SchedWriteRes`, `SchedWriteVariant`, `WriteSequence`, `SchedPredicate`, `ItinRW`, `InstRW`, `SchedAlias`.
- Integration role: this is the most complete bridge between old and new scheduling styles in this subset. It preserves old itinerary behavior while mapping the same classes/opcodes onto explicit resources and latencies, including dynamic handling for LDM/VLDM/VSTMn forms.
- Risks: many timings are marked rough or optimistic; several fallback predicates for “unknown” multi-load forms intentionally approximate resource use; some vector ops remain incompletely modeled (`CompleteModel = 0`, comment says many vector ops never got itineraries); cross-domain VFP/NEON hazards are modeled indirectly with artificial register-file resources, which is subtle and easy to break.
- Study notes: the key design idea is the `A9_DRegsVFP`/`A9_DRegsN` reservation scheme to model VFP/NEON register-file conflicts, plus dynamic `SchedWriteVariant` expansion for multi-register memory ops. If studying A9, read the file in this order: machine-model header, resource definitions, dynamic LDM/VLDM helpers, `ItinRW` mappings, then opcode-level `InstRW` overrides.
