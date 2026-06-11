# Research: sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCTargetDesc.cpp

Source group: `group-006426-1ff156981943`
Grouped report: `Docs/researches/groups/group-006426-1ff156981943_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/MCTargetDesc/AArch64MCTargetDesc.cpp`
- **Purpose / symbols:** Central registration and glue file for AArch64 MC support. It creates/registers `MCInstrInfo`, `MCSubtargetInfo`, `MCRegisterInfo`, `MCAsmInfo`, `MCInstPrinter`, code emitter, streamers, asm backends, object target streamers, and the LFI rewriter; it also defines `AArch64MCInstrAnalysis` and CodeView register mapping.
- **Dependencies / integration:** Pulls in generated register/instruction/subtarget tables, object-format streamers, target info, and MC registry APIs. `LLVMInitializeAArch64TargetMC` is the integration hub that wires the whole `MCTargetDesc` library into LLVM target discovery.
- **Risks / study notes:** This file is the best map of subsystem boundaries. `AArch64MCInstrAnalysis` embeds subtle semantic knowledge (`evaluateBranch`, `clearsSuperRegisters`, lightweight PLT parsing), so behavior changes here affect disassembly, analysis, and tooling beyond assembly emission.
