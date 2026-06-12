# Research: sources/llvm-project/lld/ELF/SyntheticSections.h

## Purpose

`SyntheticSections.h` declares the ELF linker-created section model used by LLD. Synthetic sections are represented as input sections so linker scripts can place and manipulate generated data with the same mechanisms used for object-file sections. The header covers generated unwind metadata, GOT/PLT state, dynamic relocation sections, symbol and string tables, hash/version tables, debug indexes, merge sections, architecture-specific synthetic sections, thunk containers, notes, and program header descriptors.

## Important APIs/data structures

The main data structure family is `SyntheticSection` subclasses. `EhFrameSection` and `EhFrameHeader` own `.eh_frame` CIE/FDE merging and `.eh_frame_hdr` search-table data. `GotSection`, `MipsGotSection`, `GotPltSection`, and `IgotPltSection` model GOT-like storage, including TLS descriptors, MIPS multi-GOT state, and PLT-associated GOT entries. `DynamicReloc`, `RelocationBaseSection`, `RelocationSection<ELFT>`, `AndroidPackedRelocationSection<ELFT>`, `RelativeReloc`, `RelrBaseSection`, and `RelrSection<ELFT>` describe dynamic relocation collection, sharding, finalization, and writing.

Symbol-facing sections include `StringTableSection`, `SymbolTableBaseSection`, `SymbolTableSection<ELFT>`, `SymtabShndxSection`, `GnuHashTableSection`, `HashTableSection`, `VersionDefinitionSection`, `VersionTableSection`, and `VersionNeedSection<ELFT>`. Code and branch support is represented by `PltSection`, `IpltSection`, `PPC32GlinkSection`, `IBTPltSection`, `ThunkSection`, and `PPC64LongBranchTargetSection`. Debug and merge support includes `DebugNamesBaseSection`, `DebugNamesSection<ELFT>`, `GdbIndexSection`, `MergeSyntheticSection`, `MergeTailSection`, and `MergeNoTailSection`.

Top-level helper declarations include `createSyntheticSections<ELFT>`, `createInterpSection`, `createCommentSection`, `splitSections<ELFT>`, `combineEhSections`, `writeEhdr<ELFT>`, `writePhdrs<ELFT>`, `addSyntheticLocal`, `addVerneed`, and the `PhdrEntry` program-header range descriptor.

## Control flow

Most classes follow the same lifecycle: created during synthetic-section setup, populated during relocation scanning or section splitting, filtered by `isNeeded()`, finalized by `finalizeContents()` or `updateAllocSize()`, sized by `getSize()`, then serialized by `writeTo()`. Some sections, notably `.eh_frame_hdr`, RELR, Android packed relocations, memtag global descriptors, and MIPS GOT, can change size after addresses are assigned and therefore participate in address-dependent fixed-point layout.

Dynamic relocations are collected through `RelocationBaseSection::addReloc`, `addSymbolReloc`, `addRelativeReloc`, and related helpers. Parallel scanning can add to `relocsVec`, after which `mergeRels()` and `computeRels()` consolidate and order records. `RelrBaseSection` mirrors this pattern for compressed relative relocations.

`ThunkSection` groups generated `Thunk` objects, assigns offsets, reports size, writes thunk bytes, and can identify a target input section for thunks that must sit immediately before their destination. `PhdrEntry::add` accumulates output-section ranges into program headers later consumed by the writer.

## Dependencies

The header depends on `Config.h`, `DWARF.h`, `InputSection.h`, and `Symbols.h` for linker context, debug-section parsing, input-section storage, and symbol definitions. LLVM dependencies include ELF constants, DWARF accelerator tables, string-table builders, dense/map containers, allocators, endian helpers, and parallel/threading utilities. Several declarations refer to `OutputSection`, `InputFile`, `SharedFile`, `Thunk`, and architecture-specific relocation concepts without defining them here.

## Integration points

`Writer.cpp` finalizes, sizes, filters, lays out, and writes these sections. `TargetInfo` hooks are used by GOT/PLT/thunk section writers for target-specific instruction and relocation encoding. `Thunks.cpp` creates `Thunk` objects that are stored in `ThunkSection` and may add synthetic local symbols through `addSyntheticLocal`. Dynamic relocation scanning populates relocation sections declared here, and symbol-table construction depends on `SymbolTableBaseSection` plus `StringTableSection`.

## Risks

The main risk is layout instability: many synthetic sections derive their final size or contents from addresses, and address changes can require repeated layout passes. Parallel relocation sharding must be merged deterministically and safely. MIPS GOT layout is especially complex because primary and secondary GOTs have ABI-imposed 16-bit index constraints and dynamic-loader ordering requirements. Debug index merging and `.eh_frame` processing risk malformed-output or diagnostic quality issues if input encodings are unusual. Section `isNeeded()` decisions must be conservative because linker scripts may refer to synthetic sections even when they are empty.

## Test/build signals

This header is compiled by the ELF LLD target and is template-heavy, so build coverage should instantiate 32/64-bit and endian variants. Useful behavior signals include ELF LLD tests for GOT/PLT generation, RELA/REL/RELR output, Android relocation packing, MIPS multi-GOT, `.eh_frame`/`.eh_frame_hdr`, GNU hash/sysv hash, symbol versioning, `.gdb_index`/`.debug_names`, ARM exidx, thunk insertion, memtag notes, and linker-script placement of synthetic sections.
