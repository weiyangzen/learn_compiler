# Research: sources/llvm-project/lldb/source/Symbol/ObjectFile.cpp

## Purpose
`ObjectFile.cpp` implements LLDB's base object-file orchestration: plugin discovery, object-container probing, section data access, lazy section/symbol-table construction, object identity formatting, cache hashing, and JSON parsing for object-file type metadata. It is the bridge between a `Module`, concrete object-file plugins, object containers such as archives, target/process memory, sections, and symbol tables.

## Important APIs/Data Structures
- `ObjectFile::FindPlugin(...)` has file-backed and memory-backed overloads. The file-backed path probes object container plugins, reads an initial byte window, tries object-file plugins, then tries containers again.
- `CreateObjectFromContainer` iterates `PluginManager::GetObjectContainerCallbacks()` and asks containers for an object file.
- `g_initial_bytes_to_read` controls the initial probe buffer size, currently `512`.
- `m_data_nsp`, `m_sections_up`, `m_symtab_up`, and `m_symtab_once_up` hold object bytes, lazy section lists, lazy symtabs, and one-time creation state.
- `GetSectionList`, `GetSymtab`, `ClearSymtab`, `ReadSectionData`, and `GetLoadableData` are core accessors used by higher symbol and target layers.
- `GetSymbolTypeFromName` and `GetDWARFSectionTypeFromName` classify ObjC/DWARF naming conventions.

## Control Flow
Plugin discovery first validates module/file inputs, optionally uses an archive object name without reading data, then loads the first object bytes when needed. If the module path encodes `archive.a(object.o)`, `SplitArchivePathWithObject` rewrites the module file/object name and retries container handling. Once an extractor has data, LLDB clones it for each object-file plugin so callbacks cannot corrupt shared probe state, then falls back to object containers.

Section reads delegate to the owning object file if the section belongs elsewhere. Local reads relocate once, then either read from process memory for in-memory objects or copy from mapped object data. Zero-fill sections synthesize zero bytes when the requested offset is past file-backed content.

`GetSymtab` deliberately avoids taking the module lock. It uses `llvm::call_once` to allocate a `Symtab`, locks the symtab itself during parse/finalize, tries `LoadFromCache`, and otherwise calls plugin `ParseSymtab` followed by `Finalize`.

## Dependencies
This file depends on `Module`, `ModuleSpec`, `PluginManager`, `Section`, `ObjectContainer`, `SymbolFile`, `Process`, `Target`, `SectionLoadList`, `DataBuffer`, `DataExtractor`, `Timer`, logging, `llvm::djbHash`, and LLVM JSON support. It relies on virtual/plugin methods not implemented here, including `CreateSections`, `ParseSymtab`, `CalculateType`, `GetArchitecture`, `GetByteOrder`, and `StripLinkerSymbolAnnotations`.

## Integration Points
`Module` owns or references object files and receives architecture/object-name updates. `PluginManager` provides object-file and container callbacks. `SymbolFileCommon` and `Symtab` obtain the main object symtab through this API. `Target` and `Process` provide load addresses and memory for in-memory reads. Section lists are merged into `Module::GetUnifiedSectionList()` when requested.

## Risks
- The symtab path is concurrency-sensitive; adding module locking inside `GetSymtab` can reintroduce DWARF indexing deadlocks documented in the comments.
- Initial probe behavior depends on a small byte window; plugin callbacks must tolerate partial data and offsets.
- `SplitArchivePathWithObject` uses the last `(` and trailing `)` convention; unusual filenames can be ambiguous.
- `ReadSectionData` must respect owner delegation and zero-fill bounds to avoid wrong bytes or underflow.
- `GetCacheHash` includes file/type/strata but not every possible content signature; it is only one component of cache identity.

## Test/Build Signals
Relevant validation should exercise object-file plugin selection, archive member syntax, object-container fallback, memory-backed object creation, section reads from file and process memory, zero-fill sections, symtab cache load/save, and parallel symbol-table access. Build failures would likely surface through missing virtual definitions or changed enum exhaustiveness in section/object type switches.
