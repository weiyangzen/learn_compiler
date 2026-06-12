# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PDB/ObjectFilePDB.cpp

## Purpose
`ObjectFilePDB.cpp` implements LLDB's PDB object-file plugin. It recognizes native PDB files, parses their info and DBI streams, derives UUID and architecture metadata, and exposes the PDB file as a debug-info object file.

## Important APIs and Data Structures
The main APIs are `Initialize`, `Terminate`, `CreateInstance`, `GetModuleSpecifications`, `GetArchitecture`, `initPDBFile`, and `loadPDBFile`. The helper `GetPDBUUID` converts the PDB GUID and DBI age into LLDB's CodeView PDB 7.0 UUID record. Runtime state is held in `m_file_up`, `m_allocator`, and `m_uuid` declared in the header.

## Control flow
Plugin initialization registers factory and module-spec callbacks. `CreateInstance` constructs `ObjectFilePDB`, then `initPDBFile` loads and validates the PDB file, obtains info and DBI streams, and caches the UUID. `GetModuleSpecifications` separately loads the PDB, extracts the same streams, sets UUID, maps DBI machine type to a Windows triple, and appends a matching `ModuleSpec`. `loadPDBFile` checks file magic, memory-maps the file into a byte stream, constructs `llvm::pdb::PDBFile`, and parses headers and stream data.

## Dependencies
This file depends on LLDB module, module-spec, plugin-manager, section, stream, and object-file infrastructure. It uses LLVM PDB native types (`PDBFile`, `InfoStream`, `DbiStream`, `NativeSession` headers), CodeView UUID data, file magic detection, memory buffers, and `MemoryBufferByteStream`.

## Integration points
The plugin integrates with LLDB's object-file registry and returns `eTypeDebugInfo` via the header implementation. It complements PE/COFF loading by allowing LLDB to open referenced PDB files and match them by CodeView UUID/age.

## Risks
Errors from stream access and parsing are consumed and converted into null/empty results, so diagnostics may be sparse. Architecture mapping is limited to selected PDB machine types. `CreateMemoryInstance` is unsupported. `GetAddressByteSize` is fixed at 8 in the header, which may be imprecise for 32-bit PDB metadata consumers.

## Test/Build Signals
Useful tests include valid and invalid PDB magic, corrupt headers, missing info/DBI streams, DBI machine mappings for x86, x64, ARMNT, and ARM64, and UUID matching against PE/COFF CodeView records. Build signals are successful use of LLVM native PDB APIs and plugin callback signatures.
