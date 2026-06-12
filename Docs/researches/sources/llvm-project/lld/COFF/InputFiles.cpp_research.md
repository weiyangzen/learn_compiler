# Research: sources/llvm-project/lld/COFF/InputFiles.cpp

## Purpose
`InputFiles.cpp` parses all major COFF input file kinds: archives, object files, PDB type-server dependencies, import-library members, LLVM bitcode files, and MinGW DLL inputs. It turns raw buffers into linker symbols, chunks, debug type sources, lazy archive records, import thunks, and resource/debug metadata.

## Important APIs and Data Structures
Key methods include `ArchiveFile::parse/addMember`, `ObjFile::create/parse/parseLazy`, `ObjFile::initializeChunks`, `initializeSymbols`, `initializeFlags`, `initializeDependencies`, `ImportFile::parse`, `BitcodeFile::create/parse/parseLazy`, `DLLFile::parse/makeImport`, and `getArchiveMembers`. Important helper concepts include `pendingComdat`, `sparseChunks`, COMDAT selection handling, weak aliases, ARM64EC thunk maps, debug type `TpiSource`s, and `PDBInputFile` sessions.

## Control Flow
Archive parsing registers lazy symbols, with ARM64EC/ARM64X handling to choose the correct symbol table and special skipping for imported `DllMain`. Object parsing first creates section chunks or marks COMDATs as pending, then walks symbols to create undefined, weak, common, absolute, regular, COMDAT, and associative symbols. It later resolves pending associative COMDATs, applies weak aliases, reads CodeView flags, queues PDB/type-server dependencies, and initializes ARM64EC thunk mappings. Import parsing validates the import header, creates import data symbols, thunks, auxiliary ARM64EC IAT/copy symbols, and import-check thunks. Bitcode parsing creates fake section chunks for IR symbols, handles IR COMDATs and weak externals, collects linker options, and records GC roots. DLL parsing reads PE exports and registers lazy import symbols that can synthesize `ImportFile`s on demand.

## Dependencies
This file depends on COFF object/archive/import readers, LLVM LTO input files, CodeView/PDB native sessions, DWARF cache support, symbol table APIs, chunks, debug type construction helpers, the driver enqueue/add-file paths, and target triples. It uses `COFFLinkerContext` for configuration, hybrid symbol tables, driver queues, and global instance maps.

## Integration Points
Parsed `InputFile` instances are central to symbol resolution, archive member loading, GC, ICF, map/PDB output, resource conversion, import-table construction, and LTO. `.drectve` contents produced here feed directive parsing. Debug chunks and `debugTypesObj` feed `PDB.cpp`; DWARF lookup helpers can provide diagnostics source locations. Import and DLL inputs connect MinGW auto-import and delay/import thunk generation to the writer.

## Risks
COMDAT selection rules are compatibility-sensitive, especially `LARGEST`, `SAME_SIZE`, MinGW selectany behavior, and pending associative COMDAT ordering. ARM64EC symbol naming, weak anti-dependencies, and auxiliary imports are easy to regress. ThinLTO requires unique buffer names, so archive offsets matter. Debug dependency discovery can silently defer PDB load errors until type merging. Lazy object/archive resolution comments indicate ordering compromises that can affect duplicate or undefined diagnostics.

## Test and Build Signals
Relevant tests include archive lazy loading, duplicate COMDAT selection, associative COMDATs, weak aliases, `/alternatename`, MinGW SEH association, `.drectve`, CodeView PCH/type-server dependencies, import libraries, ARM64EC imports/thunks, bitcode and ThinLTO symbol resolution, and DLL auto-import. Build signals include API changes in LLVM COFF, LTO, CodeView, PDB, or symbol/chunk constructors.

