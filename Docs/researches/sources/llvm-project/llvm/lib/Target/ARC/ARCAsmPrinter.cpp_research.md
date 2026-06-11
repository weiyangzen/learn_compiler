# Research: sources/llvm-project/llvm/lib/Target/ARC/ARCAsmPrinter.cpp

Source group: `group-006469-d58d1360b7e2`
Grouped report: `Docs/researches/groups/group-006469-d58d1360b7e2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARC/ARCAsmPrinter.cpp`
- Purpose: ARC `AsmPrinter` implementation lowering `MachineInstr` to `MCInst` and streaming GNU-style ARC assembly.
- Important symbols:
  - `ARCAsmPrinter : AsmPrinter`
  - `ARCMCInstLower MCInstLowering`
  - `emitInstruction`: verifies predicates, lowers to `MCInst`, emits to streamer.
  - `runOnMachineFunction`: enforces 4-byte function alignment.
  - `LLVMInitializeARCAsmPrinter`: target registration hook.
- Dependencies and integration:
  - Uses `ARC_MC::verifyInstructionPredicates`, `ARCMCInstLower`, `ARCInstPrinter`, and standard LLVM MC/CodeGen printer infrastructure.
  - Registered as the ARC asm-printer pass via `INITIALIZE_PASS` and `RegisterAsmPrinter`.
- Study notes:
  - Only explicit opcode special case is `ARC::DBG_VALUE`, which is asserted unreachable here.
  - `runOnMachineFunction` delegates everything else to base `AsmPrinter`.
- Risks:
  - `SmallString`/`raw_svector_ostream` are created but unused.
  - Predicate verification is a hard gate; bad feature bits or opcode tables will fail here.
