# Research: sources/llvm-project/llvm/include/llvm/CodeGen/TargetSchedule.h

Source group: `group-006182-8a8b2e69370d`
Grouped report: `Docs/researches/groups/group-006182-8a8b2e69370d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/TargetSchedule.h`
Purpose: wraps `MCSchedModel` as `TargetSchedModel` so machine scheduling code can combine static MC scheduling tables with target/subtarget instruction info. Important symbols/configuration: cached `MCSchedModel`, `InstrItineraryData`, `TargetSubtargetInfo`/`TargetInstrInfo` pointers, normalization factors (`ResourceFactors`, `MicroOpFactor`, `ResourceLCM`), toggles `EnableSchedModel` / `EnableSchedItins`, and latency/throughput APIs such as `resolveSchedClass`, `computeOperandLatency`, `computeInstrLatency`, and `computeReciprocalThroughput`. Dependencies are the MC scheduling model, itinerary tables, subtarget info, and `MachineInstr`. Integration role: scheduler-facing adapter used by pre-RA/post-RA machine scheduling, hazard recognition, and cost modeling. Risks/study notes: the header makes clear there are multiple fallback modes when sched-model or itineraries are absent; understanding which path a target uses is important because compile-time and schedule quality both depend on that resolution logic.
