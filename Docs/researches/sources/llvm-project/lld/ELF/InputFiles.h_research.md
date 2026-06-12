# Research: sources/llvm-project/lld/ELF/InputFiles.h

## Purpose
`InputFiles.h` declares the ELF linker's input-file hierarchy and the public entry points for reading, parsing, and manufacturing input files. It defines the common state shared by relocatable objects, shared libraries, bitcode files, binary blobs, and internal synthetic files, making it the bridge between raw buffers, symbols, sections, DWARF lookup, archive metadata, and target-specific file state.

## Important APIs/Data Structures
- `readFile(Ctx &, StringRef)` opens a file and returns a `MemoryBufferRef`; `parseFile` and `parseFiles` add file symbols and sections into the linker state.
- `InputFile` is the root class. It owns a `MemoryBufferRef`, an array of `Symbol *`, a vector of `InputSectionBase *`, a `Kind`, ELF identity fields, archive/script naming caches, and target side fields such as `ppc32Got2`, `mipsGotIndex`, `groupId`, and PPC64 TOC-relocation flags.
- `ELFFileBase` extends `InputFile` for ELF object and shared files. It stores section header and symbol table ranges, string table, first global symbol index, source-file metadata, feature flags, optional AArch64 pointer-auth ABI information, and a lazily initialized `DWARFCache`.
- `ObjFile<ELFT>` represents `.o` files. It declares `parse`, `parseLazy`, section/symbol initialization, COMDAT/group helpers, relocation target lookup, split-stack state, MIPS GP state, call graph profile section index, and optional `.llvm_addrsig`.
- `BitcodeFile` represents LLVM IR input and holds a `std::unique_ptr<llvm::lto::InputFile>` plus COMDAT retention state.
- `SharedFile` represents DSOs, including version definitions/needs, `DT_NEEDED`, `soname`, `isNeeded`, and unresolved required symbols used by `--no-allow-shlib-undefined`.
- `BinaryFile`, `createInternalFile`, `createObjFile`, and `replaceThinLTOSuffix` provide non-ELF, synthetic, factory, and ThinLTO path utilities.

## Control Flow
Input data is read into a `MemoryBufferRef`, classified into an `InputFile` subtype, then parsed through `parseFile`/`parseFiles`. `ObjFile<ELFT>::parse` initializes section and symbol arrays and later runs `postParse` work; lazy object and bitcode files can defer full parsing until archive extraction. Consumers call `getSections`, `getSymbols`, `getRelocTargetSym`, and ELF typed accessors after parsing. Shared objects are parsed to add exported/shared symbols, version metadata, and dependency information. Bitcode files are parsed into `llvm::lto::InputFile` objects and later handed to `BitcodeCompiler`.

## Dependencies
This header depends on `Config.h`, `Symbols.h`, lld common error/reproduce utilities, LLVM ELF object types, memory buffers, threading primitives, LTO declarations, and DWARF cache declarations. It is depended on by section handling, LTO, linker script processing, map generation, garbage collection, symbol table logic, and writer stages.

## Integration Points
The file model is central to symbol ownership (`Symbol::file`), section ownership (`SectionBase::file`), archive extraction, linker script file matching via `getNameForScript`, DWARF diagnostics through `getDwarf`, and target-specific relocation code through PPC, MIPS, and AArch64 fields. `createObjFile` is used by LTO to re-enter compiled native object buffers into normal ELF parsing. `SharedFile::isNeeded` is updated by liveness analysis and affects dynamic dependency emission.

## Risks
Many methods assert on file kind, so calling section or symbol accessors before the right parse phase or on the wrong subtype is unsafe. Symbol arrays are raw pointer arrays with manual counts, making index validation important. ELF typed access uses reinterpretation of stored ranges, so mismatched `ELFT` dispatch would corrupt interpretation. Lazy archive state, COMDAT retention, script naming caches, and shared-library `isNeeded` updates are cross-phase state and can be easy to stale or mis-sequence.

## Test/Build Signals
Build coverage comes from all ELF lld targets because the header is included broadly and has template declarations for every `ELFT`. Useful behavioral signals include tests for archive lazy extraction, `--start-lib`, linker-script file matching, `--just-symbols`, ThinLTO bitcode input, shared-library version needs, MIPS/PPC target relocations, and DWARF-enhanced diagnostics.
