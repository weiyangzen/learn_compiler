# Research: sources/llvm-project/llvm/include/llvm/Object/ELFObjectFile.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/ELFObjectFile.h`
- Purpose: adapts `ELFFile<ELFT>` into LLVM’s generic `ObjectFile` interface, with ELF-specific wrappers for sections, symbols, relocations, PLT parsing, attributes, dynamic symbols, and BB address maps.
- Important symbols: `ELFObjectFileBase` adds ELF-specific virtual hooks and feature detection; lightweight wrappers `ELFSectionRef`, `ELFSymbolRef`, `ELFRelocationRef` expose ELF-only queries on generic refs; `ELFObjectFile<ELFT>` implements symbol/section/relocation iteration and mapping between `DataRefImpl` and `ELFFile` entries. CREL state is cached in `Crels`/`CrelDecodeProblems`.
- Dependencies: directly layered on `ELF.h`, `ELFTypes.h`, `ObjectFile`, `ELFAttributeParser`, `LEB128`, `Triple`, `MCSubtargetInfo`.
- Integration role: the public ELF object backend for LLVM tools. It translates ELF concepts into `ObjectFile` semantics while preserving access to ELF-specific metadata for advanced consumers.
- Risks: several error paths call `report_fatal_error` or `llvm_unreachable`, so not every malformed-input path remains recoverable once higher-level APIs are used; `DataRefImpl` encoding is nontrivial (`d.a` section index / `d.b` symbol or relocation index / `p` raw pointer), so any extension must preserve those conventions; CREL decoding mutates mutable caches during supposedly const iteration.
- Study notes: trace object iteration from `symbol_begin`/`section_begin` to `EF` methods. The thin wrappers are useful to avoid repeated downcasts in consumers.
