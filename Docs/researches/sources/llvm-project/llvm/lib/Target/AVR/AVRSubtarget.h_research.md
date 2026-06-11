# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRSubtarget.h

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRSubtarget.h`
- Purpose: declares the AVR subtarget object and publishes subtarget-specific services and feature queries.
- Important symbols/configuration: getters for `InstrInfo`, `FrameLowering`, `TargetLowering`, `SelectionDAGInfo`, and `RegisterInfo`; generated feature accessors; hardware-specific helpers like `getIORegisterOffset`, `getELFArch`, `getIOReg*`, `getTmpRegister`, `getZeroRegister`, and `enableSubRegLiveness() = true`.
- Integration role: this is the central capability/configuration object referenced throughout the backend subset. Many decisions in lowering and instruction selection branch on `hasTinyEncoding()`, `hasADDSUBIW()`, `supportsMultiplication()`, `hasEIJMPCALL()`, and similar getters declared here.
- Dependencies: aggregates `AVRInstrInfo`, `AVRFrameLowering`, `AVRTargetLowering`, and `AVRSelectionDAGInfo`; includes generated `AVRGenSubtargetInfo.inc`.
- Risks: tmp/zero register mapping differs between normal AVR and AVRTiny (`R0/R1` vs `R16/R17`), so any code assuming fixed architectural registers must go through these helpers. The IO register offset and `SPH` availability are also feature-dependent.
- Study notes: use this header as the backend capability map; nearly every target-specific conditional seen elsewhere comes from getters defined/generated here.
