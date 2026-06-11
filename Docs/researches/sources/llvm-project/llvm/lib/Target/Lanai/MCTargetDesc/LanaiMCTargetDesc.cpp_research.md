# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCTargetDesc.cpp

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/LanaiMCTargetDesc.cpp`
Purpose: MC-layer registration for instruction info, registers, subtarget info, streamer, inst printer, asm backend, code emitter, relocation info, and MC instruction analysis. Important symbols: `createLanaiMCInstrInfo`, `createLanaiMCRegisterInfo`, `createLanaiMCSubtargetInfo`, `createLanaiMCInstPrinter`, `LanaiMCInstrAnalysis::evaluateBranch`, and `LLVMInitializeLanaiTargetMC`. Dependencies/integration: central target-registration point for the Lanai MC ecosystem. Risks/study notes: branch evaluation treats zero immediate as “probably unlinked” and refuses to resolve it, which is practical but heuristic.
