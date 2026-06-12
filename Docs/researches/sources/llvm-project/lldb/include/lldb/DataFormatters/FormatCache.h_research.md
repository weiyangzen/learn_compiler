# Research: sources/llvm-project/lldb/include/lldb/DataFormatters/FormatCache.h

## Purpose
Caches formatter lookup results by type name to reduce repeated data-visualization matching cost.

## Important APIs/Data Structures
`FormatCache` maps `ConstString` type names to `Entry`. `Entry` stores optional format, summary, and synthetic children shared pointers plus cached-state flags. APIs include typed `Get`, typed `Set`, `IsFormatCached`, and hit/miss counters.

## Control Flow
Lookup code asks the cache for a type-specific formatter. A missing or uncached entry triggers normal formatter matching, then the result is stored, including negative or null results where supported.

## Dependencies
Uses `ConstString`, `TypeFormatImpl`, `TypeSummaryImpl`, `SyntheticChildren`, and map storage.

## Integration Points
Used by `FormatManager` and language categories during `ValueObject` formatter lookup.

## Risks
Cache invalidation must track formatter revision changes. Non-cacheable formatters should not poison cached results.

## Test/Build Signals
Tests should assert hit/miss counts, null-result caching, replacement behavior, and invalidation after formatter changes.
