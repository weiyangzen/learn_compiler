# Research: sources/llvm-project/lldb/source/Core/Module.cpp

## Purpose
`Module.cpp` implements LLDB's central `Module` object, which represents one executable, shared library, object file member, or memory-loaded object participating in debugging. It owns or lazily creates object-file, symbol-file, section, unwind, type-system, diagnostic, source-mapping, and cache state for that module.

The file coordinates object identity, lifetime tracking, address and source resolution, symbol/function/type/global searches, symbol-file replacement, load-address handling, diagnostics, source path remapping, SDK remapping, and index-cache key generation. It is the bridge between high-level target/module lists and lower-level `ObjectFile`, `SymbolVendor`, `SymbolFile`, `Symtab`, `SectionList`, and language/type-system machinery.

## Important APIs/Data Structures
- Global allocation tracking uses `ModuleCollection`, `GetModuleCollection`, `Module::GetAllocationModuleCollectionMutex`, `GetNumberAllocatedModules`, and `GetAllocatedModuleAtIndex`.
- Constructors build a module from `ModuleSpec`, explicit file/architecture/object fields, or an empty placeholder. The `ModuleSpec` constructor validates extracted object-file specs before trusting local metadata.
- Lazy members include `m_objfile_sp`, `m_symfile_up`, `m_sections_up`, `m_uuid`, and `m_type_system_map`, guarded by `m_mutex` and atomic load flags.
- `GetObjectFile`, `GetMemoryObjectFile`, `GetSymbolFile`, `GetSymtab`, `GetSectionList`, `GetUnifiedSectionList`, and `GetUnwindTable` expose core subcomponents.
- Symbol-context APIs include `ResolveFileAddress`, `ResolveSymbolContextForAddress`, `ResolveSymbolContextsForFileSpec`, `CalculateSymbolContext`, and `CalculateSymbolContextModule`.
- Search APIs include `FindFunctions`, `FindFunctionSymbols`, `FindGlobalVariables`, `FindCompileUnits`, `FindTypes`, `FindSymbolsWithNameAndType`, and regex symbol searches.
- `Module::LookupInfo` encapsulates language-aware function lookup names, name type masks, basename extraction, and pruning.
- Diagnostics use `ReportWarningOptimization`, `ReportWarningUnsupportedLanguage`, `ReportErrorIfModifyDetected`, `ReportError`, `ReportWarning`, and per-message `std::once_flag` storage from `GetDiagnosticOnceFlag`.
- Source mapping uses `AddPrefixMapSearchDir`, `LoadPrefixMapsIfNeeded`, `FindSourceFile`, `RemapSourceFile`, and `RegisterXcodeSDK`.
- Cache/statistics APIs include `Hash`, `GetCacheKey`, `GetIndexCache`, `ResetStatistics`, and symbol-locator statistics storage.

## Control Flow
A `ModuleSpec`-based construction first records the instance in the allocation collection, extracts module specifications from the local file or extractor, rejects mismatched specs, then initializes architecture, file specs, symbol file spec, object name, object offset, object modification time, and file modification time. Later operations are mostly lazy: `GetObjectFile` reads size metadata, calls `ObjectFile::FindPlugin`, merges architecture from the object file, and notifies the unwind table; `GetSymbolFile` checks debugger interruption requests, creates a `SymbolVendor`, marks the symbol file loaded, and updates unwind state.

Address resolution starts by checking whether the address section belongs to this module. If so, it resolves debug info through `SymbolFile::ResolveSymbolContext`, applies file mappings to line entries, and optionally resolves symbols through the `Symtab`. It has fallback logic for synthetic symbols from stripped object files and a one-byte slide path for tail-call or trampoline addresses.

Function lookup flows through `LookupInfo::MakeLookupInfos`, which queries all language plugins when no language is specified, then through symbol-file and optional symtab searches. Auto lookups prune results after lookup by testing demangled/function-name containment, and full-name C++ searches additionally remove accidental basename-only matches.

Source remapping is deferred until needed. `LoadPrefixMapsIfNeeded` walks upward from queued search directories looking for `compilation-prefix-map.json`, parses JSON mappings, appends them to `m_source_mappings`, and then clears the search queue. Xcode SDK registration uses `HostInfo::GetSDKRoot` under a `Progress` object and updates the same mapping list.

Destruction locks the module, removes it from the global allocation collection, logs destruction, and tears down sections, symbol files, and object files in an order that avoids callbacks into partially destroyed state.

## Dependencies
This file depends on many LLDB subsystems: core address/search/section/progress/module-spec types, host file-system and host-info services, command/script interpreters, symbol classes (`CompileUnit`, `Function`, `ObjectFile`, `SymbolFile`, `SymbolVendor`, `Symtab`, `TypeSystem`, `UnwindTable`), target/process/target APIs, language plugins, diagnostics, timers, streams, and status utilities.

LLVM dependencies include JSON parsing, virtual file system access, memory buffers, signal stack traces, formatting, file-system helpers, hashing, and raw streams. The file also relies on platform-specific POSIX compatibility on Windows.

## Integration Points
`ModuleList.cpp` creates, caches, replaces, and removes `Module` instances through `ModuleSpec` matching and shared-module management. `PluginManager.cpp` indirectly participates through object-file and symbol-locator plugin selection used by `ObjectFile::FindPlugin` and `SymbolLocator` calls. `Progress.cpp` is used by SDK lookup progress reporting. `Mangled.cpp` is used during function-lookup pruning for potentially mangled names.

Runtime integration reaches `Debugger` for warnings/errors/progress, `Target` for source lookup and load addresses, `Process` for memory object files, `SymbolVendor` and `SymbolFile` for debug information, `ObjectFile` for file sections and architecture, `Language` for name interpretation, and `DataFileCache` for index-cache storage.

## Risks
- Many operations are lazy and guarded by atomics plus recursive mutexes; incorrect flag ordering could create duplicate object/symbol files or stale state.
- `GetSymbolFile` can return null when debugger interruption is requested, so callers must tolerate missing debug info.
- File modification checks are cached in `m_file_has_changed`; once set, the module is considered changed, but extractor-backed modules never reload.
- Replacing symbol files keeps old symbol vendors alive for lingering type references, increasing memory pressure.
- Function lookup pruning depends on language plugin behavior and demangling; mismatches can remove valid results or keep false positives.
- Tail-call address fallback intentionally recurses with recursion disabled; boundary conditions around zero offsets or section transitions need care.
- `LoadPrefixMapsIfNeeded` parses external JSON files from ancestor directories and silently ignores malformed or non-object values after logging.
- `GetIndexCache` intentionally leaks a global cache object to avoid destructor-order crashes.

## Test/Build Signals
Build signals include successful linkage against object-file, symbol-vendor, symbol-file, target, language, JSON, and VFS APIs. Behavioral tests should exercise module creation from matching and mismatching `ModuleSpec`s, lazy object and symbol loading, address-to-symbol-context resolution, source file and line lookup, function lookup by auto/full/basename forms, regex symbol lookup, symbol-file replacement, file-change diagnostics, prefix-map JSON remapping, Xcode SDK remapping, architecture merge behavior, and cache-key stability. Concurrency tests should stress repeated `GetObjectFile`, `GetSymbolFile`, UUID access, and shared ownership while modules are removed from lists.
