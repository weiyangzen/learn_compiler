# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCTargetDesc.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCTargetDesc.cpp`
Purpose: registers AVR MC-layer services with LLVM’s `TargetRegistry`.
Important symbols/configuration: creators for `MCInstrInfo`, `MCRegisterInfo`, `MCSubtargetInfo`, `MCInstPrinter`; registration of asm info, code emitter, ELF streamer, target streamers, asm backend in `LLVMInitializeAVRTargetMC()`.
Dependencies: `AVRELFStreamer`, `AVRInstPrinter`, `AVRMCAsmInfo`, `AVRTargetStreamer`, generated MC descs.
Integration role: MC bootstrap for assembler, disassembler, emitter, and streamer components.
Risks: `createMCStreamer()` uses generic `createELFStreamer`, while AVR-specific object target streamer separately sets eflags; split responsibilities can be easy to misread.
Study notes: central registry file for all AVR MC pieces.
