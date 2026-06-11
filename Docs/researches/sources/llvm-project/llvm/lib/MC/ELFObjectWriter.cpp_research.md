# Research: sources/llvm-project/llvm/lib/MC/ELFObjectWriter.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/MC/ELFObjectWriter.cpp`
Purpose: implements ELF relocatable object emission, including ELF headers, section layout, symbol tables, relocations, compressed debug sections, group sections, addrsig, and optional split DWO output.

Important symbols/configuration:
- `ELFWriter` owns write state for one pass (`AllSections`, `NonDwoOnly`, or `DwoOnly`) and provides header/section/symbol/relocation emission.
- `SymbolTableWriter` handles `.symtab` entry encoding and optional `.symtab_shndx` population for large section indices.
- `computeSymbolTable` classifies locals/externals, writes `STT_FILE` entries, assigns symbol indices, and records section indices.
- `writeSectionData` optionally compresses `.debug_*` sections and sets `SHF_COMPRESSED`.
- `recordRelocation` decides relocation type, addend handling, section-symbol rewriting, rename application (`.symver`), and stores relocation entries.
- `executePostLayoutBinding` finalizes `.symver`, `.weakref`, and addrsig symbol adjustments after assembly layout.

Dependencies:
- Uses large portions of MC (`MCAssembler`, `MCSectionELF`, `MCSymbolELF`, `MCExpr`, target object writer hooks), ELF binary structs, compression support, and endian writers.

Integration role:
- This is the core target-independent ELF `.o` writer used by MC assembly/object emission.
- `MCAsmBackend` chooses this writer for ELF targets and split-DWO ELF output.

Risks:
- There are many format- and target-specific special cases: MIPS relocation packing, TLS/mergeable-section symbol rules, Thumb-bit symbol values, `.symver` renaming, compressed debug section headers, and SHN_XINDEX handling.
- DWO mode forbids relocations into or out of `.dwo` sections.
- Section-symbol rewriting is optimization-sensitive; wrong choices can break linker behavior on mergeable/TLS/IFUNC cases.

Study notes:
- Read `writeObject()` first to get ordering: header, section data, groups, symtab, relocations, addrsig, strtab, then section headers.
- `recordRelocation()` is the main correctness hotspot for assembler fixups.
