# Research: sources/llvm-project/lld/ELF/InputFiles.cpp

## Purpose

`InputFiles.cpp` implements ELF linker input-file handling. It reads file buffers, identifies ELF kind and compatibility, parses object files, shared libraries, bitcode files, binary blobs, section groups, dependent libraries, architecture attributes, symbol tables, version data, and helper metadata needed by later linking stages.

## Important APIs and Data Structures

- `InputFile` is the base class for all input kinds and stores `Ctx`, `MemoryBufferRef`, file kind, archive metadata, lazy state, and cached display names.
- `ELFFileBase` is the base for ELF object/shared inputs and owns ELF kind, machine, OS ABI, string table, symbol arrays, and lazy DWARF cache.
- `ObjFile<ELFT>` parses relocatable ELF objects, sections, groups, symbols, relocations, attributes, GNU properties, addrsig, and post-parse data.
- `SharedFile` parses DSOs, dynamic tags, `DT_NEEDED`, `DT_SONAME`, version definitions/needs, exported symbols, and architecture feature notes.
- `BitcodeFile` wraps `llvm::lto::InputFile`, maps target triples to ELF machine/kind, creates lld symbols from IR symbols, handles bitcode COMDATs, dependent libraries, lazy archive members, and post-parse prevailing-symbol checks.
- `BinaryFile` embeds raw data into a `.data` section and defines `_binary_*_{start,end,size}` symbols.
- Top-level helpers include `readFile`, `parseFile`, `parseFiles`, `createInternalFile`, `createObjFile`, `replaceThinLTOSuffix`, `toStr`, and `operator<<` for diagnostics.

## Control Flow

`readFile` applies `--chroot`, opens the file through lld’s memory-buffer path, reports filesystem errors, and adds inputs to the reproduce tar when active. The driver constructs concrete input objects, then `parseFiles` dispatches by ELF specialization through `doParseFile`. Lazy archive members are parsed only enough to install `LazySymbol`s; non-lazy files are parsed into the global symbol table and input-file lists.

`ObjFile<ELFT>::parse` first handles non-parallel-sensitive section metadata: COMDAT/SHT_GROUP selection, LLVM dependent-library sections, ARM attributes, AArch64 memory-tag metadata, and early section discards. It then initializes symbols. Later driver phases call `initSectionsAndLocalSyms` and `postParse`, which complete section creation, local-symbol setup, relocation target wiring, symbol post-processing, GNU property parsing, and duplicate reporting.

`SharedFile::parse<ELFT>` scans dynamic and version sections, reads `DT_NEEDED` and `DT_SONAME`, uniquifies DSOs by soname, records needed libraries, parses version definitions/needs, reads AArch64 feature notes, and adds DSO symbols to the symbol table under both unversioned and versioned names when required. `BitcodeFile::parse` records COMDAT decisions, creates defined symbols before undefined symbols, and resolves IR dependent libraries; `parseLazy` creates lazy symbols for archive extraction.

## Dependencies

The file depends on `InputFiles.h`, `Config.h`, `DWARF.h`, `Driver.h`, `InputSection.h`, `LinkerScript.h`, `SymbolTable.h`, `Symbols.h`, `SyntheticSections.h`, `Target.h`, lld DWARF support, LLVM cached strings, LTO input files, IR object helpers, ARM/AArch64 attribute parsers, endian support, filesystem/path utilities, time tracing, and raw streams.

## Integration Points

`Driver.cpp` calls `readFile`, `createObjFile`, `parseFiles`, and concrete parse methods through `LinkerDriver::loadFiles` and `link<ELFT>`. `DriverUtils.cpp` search helpers are used to resolve dependent libraries. `SymbolTable` receives regular, lazy, shared, common, undefined, and bitcode symbols from this file. `InputSection` and synthetic-section code consume the section arrays created here. `DWARFCache` integration supports diagnostics and debug features. Target-specific ARM, AArch64, RISC-V, Hexagon, MIPS, and LTO behavior begins with metadata collected here.

## Risks

Input parsing is exposed to malformed object files and must keep bounds checks and `CHECK2` diagnostics accurate. Archive laziness and COMDAT group selection affect which files and sections enter the link, so ordering and duplicate handling are observable. Shared-library version handling is subtle: incorrect `VERSYM_HIDDEN`, `VER_NDX_LOCAL`, or soname uniquing behavior can change symbol preemption and dependency output. Bitcode symbols must preserve LTO naming and prevailing-symbol semantics. Architecture attribute aggregation can reject incompatible inputs or enable target features used later for thunks and relocations.

## Test and Build Signals

Build signals include successful template instantiation for all `ObjFile` and `SharedFile` ELF variants and availability of LLVM LTO/object APIs. Runtime signals include tests for corrupt ELF headers, file read errors, archive lazy extraction, `--whole-archive`, COMDAT groups, dependent libraries, ARM attributes, AArch64 GNU properties and memory-tag sections, shared-library sonames and symbol versions, bitcode and ThinLTO archive members, binary input symbols, duplicate symbol diagnostics, DWARF initialization, and compatibility checks across ELF class, endianness, machine, and OS ABI.
