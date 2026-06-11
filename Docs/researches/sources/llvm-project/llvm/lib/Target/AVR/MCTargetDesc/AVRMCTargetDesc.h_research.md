# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCTargetDesc.h

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRMCTargetDesc.h`
Purpose: declares AVR MC construction entrypoints and imports generated enums/helpers.
Important symbols/configuration: `createAVRMCInstrInfo`, `createAVRMCCodeEmitter`, `createAVRAsmBackend`, `createAVRELFObjectWriter`; generated register/instr/subtarget enums.
Dependencies: MC forward declarations and TableGen outputs.
Integration role: common header shared across target-info/MC/codegen layers.
Risks: generated include order matters.
Study notes: a concise declaration hub for the AVR MC layer.
