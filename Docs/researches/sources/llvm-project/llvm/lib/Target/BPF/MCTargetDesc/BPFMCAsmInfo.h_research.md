# Research: sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCAsmInfo.h

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFMCAsmInfo.h`
Purpose: BPF ELF asm-properties definition. Important configuration: endianness switch for `bpfeb`, `.L` internal/private label prefixes, ELF BSS handling, debug-info support, Dwarf CFI, 8-byte instruction alignment, and `CodePointerSize = 8`; `getStackSection` returns `nullptr`. Integration role: informs assembler/ELF/DWARF emission for BPF objects. Risk/study: the comment around `CodePointerSize` shows DWARF layout is sensitive to this value.
