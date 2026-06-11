# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMSchedule.td

Source group: `group-006483-70b0b19d7f61`
Grouped report: `Docs/researches/groups/group-006483-70b0b19d7f61_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMSchedule.td`
- Purpose: shared ARM scheduling vocabulary and matching infrastructure, independent of any single core.
- Important symbols: abstract `SchedWrite`/`SchedRead` defs (`WriteALU`, `WriteMUL32`, `WriteFPDIV64`, `WriteVLD*`, etc.), `PredicateProlog`, scheduler predicates (`IsPredicated`, `IsCPSRDefined`, AM2/AM3/addressing-mode checks), `BranchWriteRes`, `CheckBranchForm`, and the long list of ARM/FP/NEON `InstrItinClass` names.
- Dependencies: `ARM_MC`, `ARM_AM`, `ARMBaseInstrInfo`, and `ARMSubtarget` through scheduler predicate hooks.
- Integration role: instruction definitions bind to these abstract writes/itineraries, then per-core schedule files alias them to concrete pipeline resources and latencies.
- Risks and study notes: this layer is intentionally abstract, so many real timing details are deferred; regex/predicate-based matching in downstream files depends on stable opcode naming and operand conventions.
