# Research: sources/llvm-project/llvm/lib/Target/AVR/AVRSubtarget.cpp

Source group: `group-006492-acac7542bbea`
Grouped report: `Docs/researches/groups/group-006492-acac7542bbea_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/AVRSubtarget.cpp`
- Purpose: AVR subtarget construction and feature parsing.
- Important symbols: `AVRSubtarget` constructor initializes generated subtarget info, `InstrInfo`, and `TLInfo`, then parses features; `initializeSubtargetDependencies` reruns feature parsing and returns `*this`.
- Integration role: creates the per-CPU/per-feature backend configuration object used by instruction info, lowering, frame lowering, and MC codegen.
- Dependencies: generated `AVRGenSubtargetInfo.inc`, `AVRTargetMachine`, `AVR.h`.
- Risks: feature parsing happens in both the constructor initializer path and again in the body/initializer helper, so the ordering must remain valid for objects that depend on subtarget flags during construction.
- Study notes: very small file; the real subtarget surface is in the header and generated feature tables.
