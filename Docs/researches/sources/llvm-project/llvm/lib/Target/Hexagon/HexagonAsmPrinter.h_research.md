# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonAsmPrinter.h

Source group: `group-006501-eb7b78b63dea`
Grouped report: `Docs/researches/groups/group-006501-eb7b78b63dea_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonAsmPrinter.h`
- Purpose: declaration of the Hexagon asm printer pass.
- Important symbols/configuration: `HexagonAsmPrinter` subclasses `AsmPrinter`, caches `Subtarget`, overrides `runOnMachineFunction`, `isBlockOnlyReachableByFallthrough`, `emitInstruction`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `emitStartOfAsmFile`, and `emitEndOfAsmFile`, and declares Hexagon/XRay-specific lowering helpers.
- Dependencies: `HexagonSubtarget`, `AsmPrinter`, `MachineFunction`, and `MCStreamer`.
- Integration role: pass interface consumed by LLVM pass registration and by the implementation in `HexagonAsmPrinter.cpp`.
- Risks: implementation depends on `Subtarget` being set per function in `runOnMachineFunction`; callers should not assume the object is reusable without that lifecycle. The header exposes a fairly broad helper surface, so implementation changes can ripple.
- Study notes: small but useful as the contract summary for the asm-printer implementation, especially the XRay-specific entry points and the per-function `Subtarget` setup.
