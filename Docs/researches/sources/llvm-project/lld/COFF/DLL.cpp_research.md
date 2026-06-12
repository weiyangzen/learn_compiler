# Research: sources/llvm-project/lld/COFF/DLL.cpp

## Purpose

`DLL.cpp` builds the linker-synthesized chunks for Windows DLL import tables, delay-load import tables, auxiliary ARM64EC import address tables, and export tables. It implements the concrete chunk classes declared indirectly through `DLL.h` and `Chunks.h`, translating resolved import/export symbols into PE/COFF table layouts and target-specific delay-load thunks.

## Important APIs and data structures

- Import table chunks include `HintNameChunk`, `LookupChunk`, `OrdinalOnlyChunk`, `ImportDirectoryChunk`, `NullChunk`, and `AuxImportChunk`.
- `binImports` groups `DefinedImportData` symbols by DLL name using `config.dllOrder` and sorts symbols by import base name, ignoring `__imp_` and ARM64EC auxiliary prefixes where needed.
- Delay-load support uses `DelayDirectoryChunk`, architecture-specific thunk byte templates, `ThunkChunkX64/X86/ARM/ARM64`, `TailMergeChunkX64/X86/ARM/ARM64`, `TailMergePDataChunkX64`, `TailMergeUnwindInfoX64`, and `DelayAddressChunk`.
- Export table chunks include `ExportDirectoryChunk`, `AddressTableChunk`, `NamePointersChunk`, and `ExportOrdinalChunk`.
- Public entry points are `IdataContents::create`, `DelayLoadContents::create`, `DelayLoadContents::getChunks`, `DelayLoadContents::getDataChunks`, `DelayLoadContents::getDirSize`, the delay-load thunk factory helpers, and `createEdataChunks`.

## Control flow

For normal imports, `IdataContents::create` groups imports by DLL, optionally coalesces native and EC imports for hybrid images, then emits lookup table entries, address table entries, hint/name chunks, ordinal-only chunks, auxiliary IAT entries, terminators, DLL name strings, and one import directory chunk per DLL. It assigns locations back to import symbols so references to `__imp_` symbols resolve to the generated address chunks.

For ARM64X hybrid images, the import path emits dynamic relocations that let native and EC views share table storage while skipping native-only prefixes or replacing terminator slots. EC imports also get `AuxImportChunk` entries that point at import-check thunks when present.

For delay-load imports, `DelayLoadContents::create` groups imports by DLL, iterates symbol tables through `ctx.forEachSymtab`, creates one tail-merge helper thunk per DLL/view, creates one per-symbol delay thunk and `DelayAddressChunk`, records optional `__imp___load_` synthetic symbols for CFG, terminates tables, creates module-handle storage, and fills delay directory fields. It also collects x64 unwind metadata for tail-merge chunks.

For exports, `createEdataChunks` computes the base and maximum ordinal, creates the DLL name, address table, name strings for non-`NONAME` exports, forwarder strings, name pointer table, ordinal table, and export directory, then appends them to the caller-provided chunk vector.

## Dependencies

The file includes `DLL.h`, `COFFLinkerContext.h`, `Chunks.h`, `SymbolTable.h`, LLVM STL helpers, COFF object definitions, endian writers, and path helpers. It depends on `DefinedImportData`, `ImportFile`, `Export`, `SymbolTable`, `DefinedSynthetic`, `Baserel`, dynamic relocation support, and context allocation through `make`.

## Integration points

- `Driver.cpp` and later linker phases populate import, delay-load, and export symbol lists before these builders run.
- `Chunks.h` supplies all chunk base classes and machine-specific support types.
- The writer lays out the returned chunk vectors into `.idata`, `.didat`, `.text`, `.pdata`, unwind, and export sections.
- `SymbolTable` receives synthetic delay-load tail-merge and load-thunk symbols.
- ARM64EC/ARM64X integration uses `ctx.hybridSymtab`, `ctx.dynamicRelocs`, `ImportFile::hybridFile`, `impECSym`, `auxImpCopySym`, and import-check thunks.

## Risks

The code encodes PE/COFF table formats directly, so field sizes, alignments, terminators, and RVAs must match the specification. Import sorting affects deterministic output and hybrid matching. ARM64X dynamic relocation logic is delicate because native-only, EC-only, and merged imports must produce valid views from shared data. Delay-load thunk byte sequences are architecture-specific and require correct base relocations, unwind data, and helper symbol references. Export ordinal calculations assume ordinals start at one and that forwarders are represented by string chunks in the export address table.

## Test/build signals

Strong tests inspect import descriptor fields, lookup/address table contents, import-by-ordinal entries, delay-load helper thunks, generated CFG load symbols, export directory/name/ordinal/address tables, forwarder strings, and auxiliary IAT entries. ARM64EC and ARM64X tests should verify both native and EC views, dynamic relocation records, hybrid import merging, and thunk ranges. Byte-level PE tests are more useful than compile-only tests because most failures produce structurally valid but semantically wrong images.
