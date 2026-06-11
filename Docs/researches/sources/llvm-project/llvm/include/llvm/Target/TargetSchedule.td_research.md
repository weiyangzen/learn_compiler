# Research: sources/llvm-project/llvm/include/llvm/Target/TargetSchedule.td

Source group: `group-006241-73099d2061d8`
Grouped report: `Docs/researches/groups/group-006241-73099d2061d8_research.md`

## `sources/llvm-project/llvm/include/llvm/Target/TargetSchedule.td`
- Purpose: the core target-independent TableGen DSL for machine scheduling models, resources, latencies, variants, and register-renaming metadata.
- Important symbols: `SchedMachineModel`, `ProcResource`/`ProcResGroup`, `SchedReadWrite` family, `WriteRes`/`ReadAdvance`, scheduling predicates/variants (`SchedPredicate`, `SchedVar`, `SchedWriteVariant`, `SchedReadVariant`), opcode/itinerary mapping (`InstRW`, `ItinRW`, `SchedAlias`), `RegisterFile`, `RetireControlUnit`, `LoadQueue`, `StoreQueue`.
- Dependencies: builds on legacy `TargetItinerary.td`, `MCInstPredicate`, target `Instruction`/`InstrItinClass` definitions, and is consumed by TableGen backends and MCA/schedulers.
- Integration role: this is the declarative model concrete targets fill in to inform machine scheduling, llvm-mca analysis, instruction resource conflicts, and overlap verification.
- Risks/study notes: many comments describe subtle semantics not obvious from field names, especially `BufferSize`, `ReleaseAtCycles`, variadic scheduling variants, and overlap checks. `CompleteModel` and `Unsupported` flags are key for bringup versus strict verification. This file is foundational but not executable by itself; understanding requires reading a target’s actual `SchedMachineModel` instances.
