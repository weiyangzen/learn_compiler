# Research: sources/llvm-project/llvm/lib/Target/Lanai/LanaiAsmPrinter.cpp

Source group: `group-006518-b7bbf3b33fd2`
Grouped report: `Docs/researches/groups/group-006518-b7bbf3b33fd2_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/LanaiAsmPrinter.cpp`
- Purpose: lowers Lanai machine instructions to textual/MC assembly, with custom handling for calls and bundled delay-slot emission.
- Important symbols: `LanaiAsmPrinter`, `printOperand`, `PrintAsmOperand`, `emitCallInstruction`, `customEmitInstruction`, `emitInstruction`, `isBlockOnlyReachableByFallthrough`.
- Dependencies/integration: uses `LanaiMCInstLower`, `LanaiInstPrinter`, target predicate verifier, and emits extra instructions around calls (`RCA` save and stack push) before branch lowering.
- Risks/study notes: call lowering is not a 1:1 print of a machine opcode; it synthesizes multiple MC instructions and rewrites `CALL` to `BT`; bundled delay-slot traversal relies on `isInsideBundle()` semantics from earlier passes.
