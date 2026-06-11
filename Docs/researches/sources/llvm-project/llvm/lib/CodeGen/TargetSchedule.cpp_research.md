# Research: sources/llvm-project/llvm/lib/CodeGen/TargetSchedule.cpp

Source group: `group-006315-9ce411b9558b`
Grouped report: `Docs/researches/groups/group-006315-9ce411b9558b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/TargetSchedule.cpp`
- Purpose: implements `TargetSchedModel`, a higher-level wrapper over `MCSchedModel`/itineraries that computes latency, grouping, throughput, and resource-scaling information using both MC tables and target instruction hooks.
- Important symbols/configuration:
  - `ForceEnableIntervals`: hidden override for enabling resource intervals.
  - `init`: captures `TargetSubtargetInfo`, `TargetInstrInfo`, scheduling model/itineraries, and precomputes `ResourceLCM`, `MicroOpFactor`, and per-resource scaling factors.
  - `mustBeginGroup` / `mustEndGroup`: expose sched-class begin/end-group bits.
  - `getNumMicroOps`: prefers itineraries, then sched model, then falls back to transient/non-transient defaults.
  - `resolveSchedClass`: repeatedly resolves variant sched classes through `TargetSubtargetInfo::resolveSchedClass`.
  - Operand helpers `findDefIdx` / `findUseIdx` feed `computeOperandLatency`.
  - Latency/throughput APIs: `computeOperandLatency`, `computeInstrLatency` overloads, `computeOutputLatency`, `computeReciprocalThroughput`, `enableIntervals`.
- Dependencies:
  - Uses `MachineInstr`, `MachineOperand`, `MCInst`, `MCSchedClassDesc`, itineraries, proc-resource tables, and target-provided instruction latency/read-advance hooks.
- Integration role:
  - Provides a common interface for schedulers and other machine-model consumers to query latency/throughput without directly reimplementing sched-class resolution and fallback policy.
- Risks:
  - Variant sched-class resolution is bounded only by an assert-only nesting guard.
  - Incomplete scheduling models may fall back to defaults or assert in debug builds when explicit defs exceed modeled writes.
  - `capLatency` turns negative/invalid latency into `1000`; that preserves safety but can hide modeling problems behind “large but finite” values.
  - `computeOutputLatency` contains special handling for predication and unbuffered resources; those semantics are easy to break if refactored mechanically.
- Study notes:
  - The main design split is “itineraries vs modern sched model”; many functions implement both paths explicitly.
  - `computeOperandLatency` is the most behavior-rich method and worth tracing carefully.
