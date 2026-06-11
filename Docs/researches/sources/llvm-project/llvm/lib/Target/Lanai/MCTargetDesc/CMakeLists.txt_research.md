# Research: sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/CMakeLists.txt

Source group: `group-006519-6f8d1569f2cc`
Grouped report: `Docs/researches/groups/group-006519-6f8d1569f2cc_research.md`

## `sources/llvm-project/llvm/lib/Target/Lanai/MCTargetDesc/CMakeLists.txt`
Purpose: builds the Lanai MC descriptor library `LLVMLanaiDesc`. Important symbols/config: sources include asm backend, object writer, inst printer, asm info, code emitter, and target-desc registration; links `LanaiInfo`, `MC`, `MCDisassembler`, `Support`, `TargetParser`. Integration role: this is the MC/assembler/disassembler side of the backend, packaged into the `Lanai` LLVM component. Study note: no parser source is listed here, so parsing likely lives elsewhere or is absent in this subset.
