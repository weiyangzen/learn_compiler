# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/NameToDIE.cpp

## Purpose
`NameToDIE.cpp` implements a name-to-DIE-reference multimap used by manual DWARF indexes. It supports insertion before final sorting, exact and regex lookup, unit-scoped enumeration, dumping, merging, and cache serialization.

## Important APIs/data structures
The implementation wraps `UniqueCStringMap<DIERef> m_map`. Key methods are `Finalize`, `Insert`, exact `Find`, regex `Find`, `FindAllEntriesForUnit`, `Dump`, `ForEach`, `Append`, `Decode`, `Encode`, and `operator==`. The serialized map identifier is `"N2DI"`.

## Control flow
Index construction appends entries with `Insert`, then `Finalize` sorts by `DIERef` and shrinks storage. Exact `Find` iterates `equal_range(name)` and stops early if the callback returns `Stop`. Regex `Find` scans all map entries. `FindAllEntriesForUnit` resolves the skeleton unit to its non-skeleton unit and filters DIE refs by file index, section, and unit offset range.

Decoding clears the map, checks `"N2DI"`, reads count, resolves names through a string table, decodes each `DIERef`, appends entries, and sorts. Encoding writes the identifier, count, string-table offsets, and encoded DIE refs.

## Dependencies
The file depends on `NameToDIE.h`, `DWARFUnit.h`, LLDB cache/object/string/data/regex/stream utilities, and `<optional>`.

## Integration points
`ManualDWARFIndex` stores all lookup tables as `NameToDIE`. `ManualDWARFIndexSet` serializes groups of these maps. `DWARFIndex::DIERefCallback` turns returned `DIERef`s into `DWARFDIE`s for callers.

## Risks
Lookups require sorted `UniqueCStringMap`; decoded maps must be sorted because `ConstString` pointer ordering changes across processes. Empty strings are rejected in cache data. Regex lookup is linear over all entries.

## Test/build signals
Tests should cover exact lookup with duplicates, stop-callback semantics, regex lookup, append/finalize behavior, unit filtering for split DWARF, encode/decode sorting, and equality.
