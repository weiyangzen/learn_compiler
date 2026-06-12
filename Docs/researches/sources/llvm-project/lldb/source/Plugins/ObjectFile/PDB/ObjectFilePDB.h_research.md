# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PDB/ObjectFilePDB.h

## Purpose
This header declares `ObjectFilePDB`, LLDB's object-file representation for PDB debug-info files. It defines PDB-specific plugin callbacks and minimal `ObjectFile` protocol behavior.

## Important APIs and Data Structures
`ObjectFilePDB` derives from `lldb_private::ObjectFile`. It declares plugin lifecycle and factory methods, `loadPDBFile`, module-spec discovery, architecture and UUID accessors, and `GetPDBFile`. It uses `llvm::BumpPtrAllocator` and `std::unique_ptr<llvm::pdb::PDBFile>` for native PDB storage, plus an LLDB `UUID` cache.

## Control flow
Construction stores the generic object-file inputs. `CreateInstance` in the implementation initializes the PDB file via `initPDBFile`. Most object-file methods are intentionally minimal: header parsing returns true, no sections or symtab are created here, the file is not executable, and type/strata are debug-info/user.

## Dependencies
The header depends on LLDB `ObjectFile`, `ArchSpec`, and LLVM PDB native declarations. It exposes LLVM PDB internals directly through `GetPDBFile`, making downstream symbol-file code able to inspect the parsed PDB.

## Integration points
The class plugs into LLDB's object-file registry under `pdb`. It is expected to be consumed by higher-level debug-info handling rather than normal executable loading. UUID and architecture data feed module matching and debug-file selection.

## Risks
The no-op section and symbol methods mean consumers must not expect PDB symbols through normal `ObjectFile::ParseSymtab`. Memory-backed PDB creation is unsupported. The fixed little-endian and 8-byte address-size methods may need careful handling for 32-bit PDBs.

## Test/Build Signals
Compile-time checks include `ObjectFile` virtual method conformance and availability of LLVM PDB types. Runtime tests should verify construction through `CreateInstance`, PDB UUID extraction, architecture mapping, and interaction with symbol-file code that calls `GetPDBFile`.
