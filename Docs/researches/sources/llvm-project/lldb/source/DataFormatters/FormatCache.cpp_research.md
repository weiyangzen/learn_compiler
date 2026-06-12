# Research: sources/llvm-project/lldb/source/DataFormatters/FormatCache.cpp

## Purpose

`FormatCache.cpp` implements a small thread-protected cache from type names to resolved formatter objects. It caches format, summary, and synthetic lookup results independently, including negative results represented by null shared pointers.

## Important APIs and Data Structures

- `FormatCache::Entry` stores cached flags and shared pointers for `TypeFormatImplSP`, `TypeSummaryImplSP`, and `SyntheticChildrenSP`.
- `Entry::IsCached<T>()`, `Get()`, and `Set()` are specialized/overloaded for the three formatter pointer types.
- `FormatCache::Get<T>()` looks up an entry, updates hit/miss counters, and returns whether that formatter kind had been cached.
- `Set()` overloads cache each formatter kind.
- `Clear()` erases all entries under a recursive mutex.

## Control Flow

`Get()` locks the cache, indexes `m_entries[type]`, checks the kind-specific cached flag, returns the stored pointer on hit, and resets the output pointer on miss. `Set()` locks and records the pointer plus cached flag for the selected kind. `Clear()` drops every entry, usually after formatter state changes.

## Dependencies

The file depends on `FormatCache.h`, `ConstString`, LLDB formatter shared-pointer types, STL maps, and recursive mutex support.

## Integration Points

`FormatManager` and `LanguageCategory` use this cache to avoid repeated category/language formatter searches for the same type. `FormatManager::Changed()` clears caches when categories or formatter definitions change.

## Risks

Using `m_entries[type]` in `Get()` creates an empty entry on every miss, so cache size can grow for many uncacheable lookup keys. The local `auto entry = m_entries[type]` copies the entry; reads are fine, but future changes to mutate through that copy would be wrong. Negative caching is intentional but can become stale if caches are not cleared on every formatter change.

## Test/Build Signals

Build signals include DataFormatters compilation. Runtime signals include cache hit/miss counters, repeated formatter lookup avoiding category scans, null-result caching, and cache clearing after category changes or language-category changes.
