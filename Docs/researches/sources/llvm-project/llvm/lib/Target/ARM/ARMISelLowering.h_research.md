# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.h

Source group: `group-006478-364524b5365c`
Grouped report: `Docs/researches/groups/group-006478-364524b5365c_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMISelLowering.h`
- Purpose: declares `ARMTargetLowering`, the ARM backend’s `TargetLowering` implementation for SelectionDAG legalization, call lowering, inline asm, atomics, vector lowering, and late target-specific combines.
- Important symbols/configuration: `ARM::Rounding`, `RoundingBitsPos`, `FPStatusBits`, `FPReservedBits`; `ARMTargetLowering` state (`Subtarget`, `RegInfo`, `Itins`, `InsertFencesForAtomic`, `HasStandaloneRem`); `ByValCopyKind`; `VMOVModImmType`; `ARM::createFastISel`.
- Key API surface: overrides for `LowerOperation`, `ReplaceNodeResults`, `EmitInstrWithCustomInserter`, `PerformDAGCombine`, addressing-mode legality, inline-asm constraint handling, atomic IR expansion hooks, call/return lowering, split CSR support, and complex deinterleaving creation.
- Dependencies visible here: core LLVM codegen/DAG headers, ARM base info, `MachineFunction`, `SelectionDAG`, IR types, inline asm support, and ARM subtarget/target machine forward declarations.
- Integration role: this is the central contract between generic LLVM IR legalization and ARM-specific instruction selection/legalization; private helpers show the main subsystems it coordinates, including TLS/global address lowering, EH/SjLj, Windows div/rem expansion, VFP/NEON/MVE vector handling, byval/tail-call ABI details, and stack/rounding-control operations.
- Risks and study notes: this is a very wide ABI-sensitive interface, so changes can silently affect calling conventions, TLS models, atomics, or platform-specific codegen. Study it by grouping methods into themes: DAG combines, address legality, inline asm, atomics, calls/returns, and per-op lowering helpers (`Lower*` methods).
