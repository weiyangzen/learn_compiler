# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiSubtarget.h

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiSubtarget.h`
Purpose: subtarget container exposing Lanai backend components to the rest of LLVM. Important symbols: getters for instr info, frame lowering, register info, target lowering, and DAG info; `enableMachineScheduler()` returns true. Dependencies/integration: central hub used by target machine and codegen passes. Risks/study notes: only one embedded `LanaiInstrInfo`/`TLInfo` instance exists here, so subtarget specialization appears coarse-grained.
