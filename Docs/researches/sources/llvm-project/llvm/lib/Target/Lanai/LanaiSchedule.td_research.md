# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiSchedule.td

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiSchedule.td`
Purpose: scheduling/itinerary model for Lanai. Important symbols: functional units `ALU_FU`/`LDST_FU`, itinerary classes `IIC_*`, `LanaiItinerary`, `LanaiSchedModel`, resources `ALU`/`LdSt`, and write resources with fixed latencies. Dependencies/integration: referenced by instruction format/instruction defs through `Sched<[Write...]>`; used by machine scheduler. Risks/study notes: model is intentionally sparse (`CompleteModel = 0`, no post-RA scheduler), so scheduling quality depends heavily on simple latency/resource assumptions rather than a full per-op model.
