# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/ManualDWARFIndex.cpp

## Purpose
`ManualDWARFIndex.cpp` implements a full or partial DWARF name index by scanning DIEs. It is used when accelerator tables are absent and as a fallback when `.debug_names` covers only part of the debug info.

## Important APIs/data structures
Core methods include `Index`, `IndexImpl`, `IndexUnit`, `IndexUnitImpl`, lookup overrides, `Dump`, cache `Decode`/`Encode`, `IsPartial`, `GetCacheKey`, `LoadFromCache`, and `SaveToCache`. The index data lives in `IndexSet<NameToDIE> m_set`, with separate maps for function basenames, fullnames, methods, selectors, Objective-C class selectors, globals, types, and namespaces.

## Control flow
`Index` uses `std::call_once` to build once. `IndexImpl` first tries the index cache. If not loaded, it collects units from the main debug info and eligible type units from `.dwp`, excluding units/signatures already covered by `.debug_names`. It extracts DIEs in parallel with scoped cleanup, indexes units in parallel into per-thread `IndexSet`s, then merges and finalizes each `NameToDIE` map in parallel.

`IndexUnit` redirects skeleton units with DWO IDs to their `.dwo` or `.dwp` content and avoids indexing incomplete skeleton fallback data except specific module cases. `IndexUnitImpl` walks selected DIE tags, extracts names, declarations, linkage names, address/location information, specifications, and then inserts DIE refs into appropriate maps based on tag, language, Objective-C name parsing, method classification, and global/static variable rules.

## Dependencies
The file depends on `ManualDWARFIndex.h`, ObjC language support, `DWARFDebugInfo`, `DWARFDeclContext`, `LogChannelDWARF`, `SymbolFileDWARFDwo`, LLDB cache/progress/module/object utilities, `DataEncoder`, `DataExtractor`, `Timer`, and LLVM `ThreadPool`.

## Integration points
It implements the `DWARFIndex` interface for `SymbolFileDWARF`. `DebugNamesDWARFIndex` embeds it as a fallback. `NameToDIE` and `ManualDWARFIndexSet` provide map storage and serialization.

## Risks
Parallel indexing requires each worker to write only to its own set before merging. Split-DWARF routing must avoid indexing poor-quality skeleton DIEs. Cache keys must distinguish full and partial indexes to prevent stale partial data from serving full-index requests.

## Test/build signals
Tests should cover cache encode/decode, full vs partial cache keys, parallel indexing determinism, DWO/DWP routing, Objective-C selector maps, globals/static variables, regex lookups, and parity with accelerator indexes.
