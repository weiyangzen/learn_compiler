# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/PECOFF/ObjectFilePECOFF.h

## Purpose
This header declares `ObjectFilePECOFF`, LLDB's object-file plugin class for PE/COFF binaries. It defines the plugin surface, PE/COFF header models, section handling, symbol handling, debug-file discovery, unwind creation, and address translation helpers.

## Important APIs and Data Structures
The class derives from `lldb_private::ObjectFile` and exposes factory, plugin, module-spec, save-core, magic, symbol-type mapping, object protocol, debug link, PDB path, dependency, entry/base address, type/strata, and call-frame-info APIs. Internal data structures model DOS headers, COFF headers, optional headers, data directories, and section headers. Cached state includes `m_dos_header`, `m_coff_header`, `m_coff_header_opt`, `m_sect_headers`, `m_image_base`, `m_entry_point_address`, optional dependency file list, `m_binary`, and UUID.

## Control flow
Consumers create an instance from file data or memory data, then call `ParseHeader`. Parsing fills header and section state, after which sections, symbols, UUIDs, imports, and unwind data are derived lazily. `GetAddress`, `GetRVA`, `GetFileAddress`, and image-data readers translate between RVAs, image-base file addresses, sections, and process memory.

## Dependencies
The header depends on LLDB `ObjectFile`, `SaveCoreOptions`, and LLVM `COFFObjectFile`. It exposes `std::optional`, vectors, LLDB `DataExtractor`, `CallFrameInfo`, and `FileSpec` types through signatures.

## Integration points
`ObjectFilePECOFF` is integrated with LLDB plugin registration, target load addresses, symbol tables, module dependencies, PDB/debuglink lookup, Windows minidump saving, and x64 exception-directory unwind support. It is also referenced by `PECallFrameInfo`.

## Risks
PE/COFF has separate file offsets, RVAs, image-base addresses, and loaded addresses; misuse of the translation helpers can create incorrect section or symbol addresses. Optional header data may be missing for object files, making image-base and data-directory behavior conditional. `CreateCallFrameInfo` is only meaningful for AMD64 exception tables.

## Test/Build Signals
Compile-time signals include conformance to `ObjectFile` virtual methods and consistency with implementation definitions. Runtime tests should cover parsing, in-memory instances, load addresses, section lists, symbols, UUIDs, imports, debug-file references, and call-frame-info creation.
