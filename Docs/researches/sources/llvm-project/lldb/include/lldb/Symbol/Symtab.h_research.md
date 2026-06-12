# Research: sources/llvm-project/lldb/include/lldb/Symbol/Symtab.h

## Purpose
`Symtab.h` declares LLDB's symbol table container for an `ObjectFile`. It stores `Symbol` entries, builds name and address indexes, supports symbol lookup/filtering, and can serialize/load finalized symbol tables through LLDB's index cache.

## Important APIs and Data Structures
`lldb_private::Symtab` owns a vector of `Symbol`, a file-address-to-index range map, maps from `FunctionNameType` to `UniqueCStringMap<uint32_t>`, and cache state flags. Public enums classify debug filtering and visibility filtering.

Important APIs include `Reserve`, `Resize`, `AddSymbol`, `Finalize`, `PreloadSymbols`, `SectionFileAddressesChanged`, dumping, symbol lookup by ID/index/type/name/regex/address, parent symbol discovery, function-symbol lookup into `SymbolContextList`, sorting indexes by value, encode/decode, cache key generation, save/load cache, cache-state accessors, and name-map population.

## Control Flow
Object-file parsers populate the table, then `Finalize` prepares lookup indexes. Name indexes and address indexes are lazily initialized by private helpers. Lookup methods append matching indexes or return symbols filtered by type, debug-ness, and visibility. Address lookups use `FileRangeToIndexMap`, whose comparator prefers external symbols, then weak symbols, then non-debug symbols over debug entries. Cache APIs encode/decode finalized tables when object-file signatures and modification times allow.

## Dependencies
The header depends on `UniqueCStringMap`, `Symbol`, range maps, LLDB private declarations, mutexes, maps, vectors, regular expressions, streams, targets, data encoders/extractors, and string-table helpers.

## Integration Points
`Symtab` is owned by `ObjectFile`, used by `SymbolFile`, `Module`, function lookup, disassembly, breakpoint resolution, and unwind decisions. It integrates with the module index cache to reduce startup work and with `SymbolContextList` for symbol query results.

## Risks
Indexes are mutable and lazily computed, requiring correct locking through `m_mutex`. `SectionFileAddressesChanged` must invalidate address-sensitive indexes. Cache correctness depends on object-file signatures and hashes. Synthetic symbol names are handled lazily and outside normal name indexes, which can make lookup performance and behavior special. Address-range ranking can choose a different symbol than callers expect when multiple symbols cover an address.

## Test/Build Signals
Tests should cover finalization, name/type/regex/address lookups, debug and visibility filters, parent symbol selection, synthetic name lookup, cache encode/decode with UUID mismatch, address-index invalidation, and thread-safe repeated lookup. Build signals include compatibility with `ObjectFile` and `Symbol` serialization APIs.
