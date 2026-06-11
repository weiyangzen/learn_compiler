# Research: sources/llvm-project/llvm/include/llvm/MC/MCDwarf.h

Source group: `group-006220-9133c107aaad`
Grouped report: `Docs/researches/groups/group-006220-9133c107aaad_research.md`

## `sources/llvm-project/llvm/include/llvm/MC/MCDwarf.h`
Purpose: comprehensive DWARF line-table, file-table, CFI, and assembly-source debug support for MC. Important symbols: `MCDwarfLineStr`, `MCDwarfFile`, `MCDwarfLoc`, `MCDwarfLineEntry`, `MCLineSection`, `MCDwarfLineTable(Header)`, `MCDwarfLineAddr`, `MCCFIInstruction`, `MCDwarfFrameInfo`, `MCDwarfFrameEmitter`. Dependencies: string tables, MD5, source manager, streamers, symbols, sections, MC context/backend. Integration role: central debug/unwind support used by assemblers, object streamers, and frame emitters across object formats. Risks/study notes: API surface is broad and version-sensitive (DWARF v2/v5, split line tables, reloc vs line_str); `MCCFIInstruction` stores heterogeneous payloads in a variant, making opcode/payload consistency essential.
