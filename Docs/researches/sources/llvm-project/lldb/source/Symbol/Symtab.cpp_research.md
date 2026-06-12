# Research: sources/llvm-project/lldb/source/Symbol/Symtab.cpp

## Purpose
`Symtab.cpp` implements LLDB's symbol table container, including symbol storage, lazy name indexes, lazy address indexes, function-name variant lookup, regex/type filtering, symbol-context conversion, parent/sibling lookup, and persistent cache encode/decode.

## Important APIs/Data Structures
- `m_symbols` is the primary `std::vector<Symbol>`.
- `m_name_to_symbol_indices` stores `UniqueCStringMap<uint32_t>` indexes for full/none, base, method, and selector name types.
- `m_file_addr_to_index` maps file-address ranges to symbol indexes.
- `m_name_indexes_computed` and `m_file_addr_to_index_computed` gate lazy index construction.
- `InitNameIndexes`, `RegisterMangledNameEntry`, and `RegisterBacklogEntry` build demangled and language-aware lookup maps.
- `InitAddressIndexes` builds address ranges and synthesizes missing symbol sizes.
- `Encode`, `Decode`, `SaveToCache`, and `LoadFromCache` persist symbols and name maps.

## Control Flow
Mutation APIs such as `Reserve`, `Resize`, and `AddSymbol` are designed for callers that already hold the symtab mutex. Adding a symbol invalidates name and address indexes. Public lookup/dump paths generally lock `m_mutex`, initialize needed indexes, and then query vectors/maps.

Name indexing skips trampolines and auto-generated synthetic names, indexes mangled and demangled names, strips linker annotations when needed, and asks loaded language plugins for method-name variants. For mangled code/resolver symbols, `RichManglingContext` extracts base and declaration-context names. Constructors/destructors establish class contexts; other methods may be backlogged until class contexts are known.

Address indexing records all address-valued symbols, sorts ranges, builds section ranges, and fills zero-sized symbols using either the next symbol address or the end of the containing section. Finalization initializes address indexes, shrinks storage, and saves cache data.

Cache encoding writes an object-file `CacheSignature`, string table, `SYMB` identifier, version, symbols, and non-empty C-string maps. Decoding validates signature/version, reconstructs symbols through the module section list, decodes name maps, and sorts decoded maps because `ConstString` pointer ordering is process-dependent.

## Dependencies
The file depends on `DataFileCache`, `Module`, `RichManglingContext`, `Section`, `ObjectFile`, `Symbol`, `SymbolContext`, `Language`, `DataEncoder`, endian helpers, `RegularExpression`, `Stream`, `Timer`, LLVM arrays/strings, and `djbHash`.

## Integration Points
`ObjectFile::GetSymtab` creates and finalizes this table. `SymbolFileCommon::GetSymtab` can add debug-symbol-file symbols to the main symtab. `Module` and `Target` symbol searches consume name/type/regex/address lookup APIs. `SymbolContextList` receives converted symbol indexes. The module index cache stores encoded symtabs by object/module cache keys.

## Risks
- Several performance-oriented APIs require external locking; misuse can race with lazy indexes.
- `FindSymbolByID` uses `bsearch` and assumes sorted-by-ID symbol storage.
- Synthesized sizes depend on sorted address ranges and section containment; overlapping or unusual symbols can get surprising sizes.
- Name-index filtering intentionally excludes some Itanium mangled entities and synthetic names, which affects lookup completeness.
- Cache correctness depends on `CacheSignature` and current cache version; stale signatures remove cache files.

## Test/Build Signals
Tests should cover name lookup for mangled/demangled/base/method/selector variants, linker annotation stripping, synthetic symbol fallback by file address, regex/type/visibility filters, address containment and size synthesis, duplicate removal after sorting, cache round trips including decoded C-string map sorting, and concurrent lookup after lazy initialization.
