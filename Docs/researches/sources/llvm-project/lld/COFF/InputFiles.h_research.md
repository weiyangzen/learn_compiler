# Research: sources/llvm-project/lld/COFF/InputFiles.h

## Purpose
`InputFiles.h` defines the COFF linker's input-file class hierarchy and public parsing interfaces for archives, objects, PDB dependencies, import libraries, bitcode, and DLLs.

## Important APIs and Data Structures
`InputFile` stores the memory buffer, parent archive name, directives, owning `SymbolTable`, file kind, and lazy flag. Derived classes are `ArchiveFile`, `ObjFile`, `PDBInputFile`, `ImportFile`, `BitcodeFile`, and `DLLFile`. Public helpers include `getArchiveMembers`, `isBitcode`, `replaceThinLTOSuffix`, `toString(const InputFile *)`, and the `COFFSyncStream` insertion operator. `ObjFile` exposes chunk/debug/guard symbol collections, symbol lookup by COFF index, debug-section access, flags such as `feat00Flags`, `pchSignature`, `hotPatchable`, `mergedIntoPDB`, and debug type state.

## Control Flow
The header establishes a common `parse()` contract. Archive inputs register lazy members, object inputs produce chunks and symbols, PDB inputs create type-server sessions, import inputs produce import symbols and thunks, bitcode inputs integrate with LTO, and DLL inputs lazily synthesize import-file records. Several private `ObjFile` helpers define the section/symbol initialization phases used by `InputFiles.cpp`.

## Dependencies
The header depends on `Config`, LLD common LLVM aliases, LLVM archive/COFF object types, dense containers, string saving, and forward declarations for PDB, LTO, chunks, symbols, DWARF, and linker context objects.

## Integration Points
The class hierarchy is consumed throughout COFF linking: the driver owns/enqueues input instances, the symbol table stores symbol ownership by file, GC/ICF and writer operate on chunks exposed by `ObjFile`, PDB generation consumes debug chunks and module descriptors, and LTO consumes `BitcodeFile`.

## Risks
Because many subsystems store raw pointers to these objects, lifetime is assumed to be arena- or context-managed. Public vectors expose mutable internal state, especially symbols and chunks, so callers can depend on initialization ordering. Header changes have broad rebuild and compatibility impact across the COFF backend.

## Test and Build Signals
Compile failures in this header usually cascade widely. Behavioral coverage comes from tests for every input kind, symbol ownership, lazy loading, debug info, import libraries, LTO, ARM64EC, and MinGW DLL import behavior.

