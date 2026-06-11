# Research: sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRInstPrinter.cpp

Source group: `group-006493-ba4538748aa0`
Grouped report: `Docs/researches/groups/group-006493-ba4538748aa0_research.md`

## `sources/llvm-project/llvm/lib/Target/AVR/MCTargetDesc/AVRInstPrinter.cpp`
Purpose: prints `MCInst` back to AVR assembly syntax.
Important symbols/configuration: custom printing for `ld/st` with predec/postinc syntax, `getPrettyRegisterName()` lowering register pairs to low register like GCC, `printOperand`, `printPCRelImm`, `printMemri`.
Dependencies: generated `AVRGenAsmWriter.inc`, `AVRMCTargetDesc`, MC asm info/register info.
Integration role: asm output path for MC/disassembly and inline presentation.
Risks: hand-written `ld/st` formatting must stay aligned with parser/disassembler conventions; incomplete disassembly operands fall back to `<unknown>` in `printPCRelImm`.
Study notes: custom pretty-printing is mostly about GCC-compatible register and memory syntax.
