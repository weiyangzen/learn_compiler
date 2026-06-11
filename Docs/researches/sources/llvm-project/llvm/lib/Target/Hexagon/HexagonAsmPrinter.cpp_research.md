# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonAsmPrinter.cpp

Source group: `group-006501-eb7b78b63dea`
Grouped report: `Docs/researches/groups/group-006501-eb7b78b63dea_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonAsmPrinter.cpp`
- Purpose: lowers Hexagon `MachineInstr`/bundles to MC and assembly output, emits ELF target attributes, and implements Hexagon-specific XRay sled lowering.
- Important symbols/configuration: `printOperand`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `smallData`, `ScaleVectorOffset`, `HexagonProcessInstruction`, `emitInstruction`, `emitStartOfAsmFile`, `emitEndOfAsmFile`, `emitAttributes`, `LowerPATCHABLE_*`, and `EmitSled`.
- Dependencies: `AsmPrinter`, `HexagonInstPrinter`, `HexagonMCExpr`, `HexagonMCInstrInfo`, `HexagonTargetStreamer`, register/subtarget info, and `HexagonLowerToMC`.
- Integration role: the backend’s final textual/object emission stage. It canonicalizes bundles before emission, rewrites certain pseudos/aliases to raw encodings, materializes `CONST32/CONST64` via small-data sections for object output, scales vector offsets, preserves labels for address-taken fallthrough blocks, and emits XRay sled packets with explicit control-flow and save/restore sequences.
- Risks: large manual rewrite table overlaps semantically with parser/disassembler remapping and can drift. Section switching in `smallData` is stateful and ELF-specific. XRay event lowering explicitly notes a register-move aliasing hazard when source/destination argument registers conflict, and fixed sled sizing is a correctness requirement for runtime patching.
- Study notes: `emitInstruction` shows the normal packet path; `HexagonProcessInstruction` is the opcode-rewrite hub. Compare constant materialization here with `processInstruction` in the asm parser.
