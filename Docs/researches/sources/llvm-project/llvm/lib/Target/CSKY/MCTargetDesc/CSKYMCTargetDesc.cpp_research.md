# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCTargetDesc.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CSKYMCTargetDesc.cpp`
- Purpose: central MC-target registration for CSKY plus a small `MCInstrAnalysis` implementation.
- Important symbols: `createCSKYMCAsmInfo`, `createCSKYMCInstrInfo`, `createCSKYMCRegisterInfo`, `createCSKYMCSubtargetInfo`, `createELFStreamer`, `createCSKY*TargetStreamer`, and `LLVMInitializeCSKYTargetMC`.
- Configuration details: frame CFA is initialized from `CSKY::R14`; register info uses `CSKY::R15` as the return address/root init register; empty CPU defaults to `"generic"`.
- Integration role: binds together asm backend, code emitter, instruction printer, streamers, subtarget info, and instruction analysis through `TargetRegistry`.
- `CSKYMCInstrAnalysis::evaluateBranch` computes branch/jump targets from immediates and applies 4-byte alignment masking for `LRW16/LRW32/JSRI32/JMPI32`.
- Risks/study notes: target calculation logic depends on operand ordering conventions (`last operand` for many branches); only ELF object streaming is supported here, and non-ELF returns `nullptr` for object target streamer.
