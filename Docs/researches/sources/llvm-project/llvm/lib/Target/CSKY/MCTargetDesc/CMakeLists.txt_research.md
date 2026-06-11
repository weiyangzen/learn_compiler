# Research: sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CMakeLists.txt

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the `LLVMCSKYDesc` MC/descriptor library.
- Important symbols/configuration: includes asm backend, ELF writer/streamer, inst printer, asm info, target desc, code emitter, and target streamer sources; links `CSKYInfo`, `CodeGenTypes`, `MC`, `Support`, `TargetParser`.
- Dependencies: LLVM MC layer and target-parser infrastructure.
- Integration role: this is the core MC support library consumed by assembler, disassembler, object emission, and asm printing.
- Risks: none in logic.
- Study notes: this file delineates what LLVM treats as the CSKY MC surface.
