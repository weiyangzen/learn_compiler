# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PECOFF/ObjectFilePECOFF.cpp

## Purpose
`ObjectFilePECOFF.cpp` implements LLDB's Portable Executable/Common Object File Format reader. It recognizes PE/COFF files, extracts module specifications, parses DOS/COFF/optional/section headers, builds sections and symbols, discovers debug links and PDB paths, handles dependent DLL imports, exposes Windows x64 unwind information, and delegates Windows core saving.

## Important APIs and Data Structures
Key public methods include plugin lifecycle, `DebuggerInitialize`, `CreateInstance`, `CreateMemoryInstance`, `GetModuleSpecifications`, `SaveCore`, `MagicBytesMatch`, `ParseHeader`, `SetLoadAddress`, `ParseSymtab`, `CreateSections`, `GetUUID`, `GetDebugLink`, `GetPDBPath`, `GetDependentModules`, `GetEntryPointAddress`, `GetArchitecture`, `CalculateType`, and `CreateCallFrameInfo`. Important helpers include `GetDebugLinkContents`, `GetCoffUUID`, `CreateBinary`, `ParseDOSHeader`, `ParseCOFFHeader`, `ParseCOFFOptionalHeader`, `ParseSectionHeaders`, `AppendFromExportTable`, and `AppendFromCOFFSymbolTable`. The local `PluginProperties` reads generated ABI settings and module ABI maps.

## Control flow
File creation maps enough bytes to check `MZ`, remaps the full file if needed, constructs `ObjectFilePECOFF`, parses headers, and creates an LLVM `COFFObjectFile`. Module-spec scanning creates a COFF binary from the extractor, derives UUID, applies global or module-specific ABI overrides, maps machine type to a Windows triple, and appends specs. Header parsing reads DOS header, seeks to PE signature, reads COFF header, optional header, and section headers. Symbol parsing first appends exports, then COFF symbols while deduplicating exports with matching RVAs. Section creation adds a synthetic header section and one LLDB section per COFF section with type and permissions. Dependent modules are parsed lazily from import directories.

## Dependencies
The implementation depends on LLDB module, plugin, section, target, process, settings, logging, stream, timer, UUID, and save-core APIs. It uses LLVM COFF object APIs, CodeView debug info, CRC32, memory buffers, target-parser host triple logic, and generated PE/COFF property includes.

## Integration points
The plugin registers with `PluginManager` and creates debugger settings under `plugin.object-file.pe-coff`. It integrates with PDB lookup through CodeView records, GNU debuglink through `.gnu_debuglink`, unwind through `PECallFrameInfo`, and core saving through `SaveMiniDump`. Target loading uses `SetLoadAddress` to place sections relative to the PE image base.

## Risks
The magic check only validates `MZ`; full PE validation happens later. Big COFF symbol tables are explicitly unsupported in `AppendFromCOFFSymbolTable`. UUID fallback may require CRC over the entire object, which can be costly. Section-name string-table handling depends on symbol-table offsets. ABI override matching has multiple case/suffix paths that can surprise users if module names collide. Non-Windows `SaveCore` returns false through the helper.

## Test/Build Signals
Tests should load PE32 and PE32+ executables and DLLs for x86, x64, ARMNT, ARM64, and ARM64X; verify sections, permissions, entry points, image base, import DLLs, export and COFF symbols, PDB path/debuglink extraction, UUID fallback, ABI settings, and x64 unwind plan creation. Build signals include generated properties compiling and LLVM COFF APIs matching expected signatures.
