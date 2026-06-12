# Research: sources/llvm-project/libunwind/src/FrameHeaderCache.hpp

## Purpose

`FrameHeaderCache.hpp` implements a small MRU cache for unwind section metadata discovered while iterating ELF program headers. It is designed to speed repeated unwinding in processes with many DSOs by avoiding repeated program-header searches for nearby PCs.

## Important APIs/Data Structures

- `class FrameHeaderCache`: hidden libunwind cache type.
- `CacheEntry`: stores one `UnwindInfoSections` value plus a singly linked-list pointer. `LowPC()` and `HighPC()` derive the covered text range from `dso_base` and `text_segment_length`.
- `kCacheEntryCount = 8`: fixed cache capacity.
- `Entries[8]`: statically allocated entry storage, avoiding the C++ standard library and heap allocation.
- `MostRecentlyUsed` and `Unused`: singly linked lists for active entries and free entries.
- `find(dl_phdr_info *PInfo, size_t, void *data)`: searches for `targetAddr` in cached ranges and copies section info to the callback data on hit.
- `add(const UnwindInfoSections *UIS)`: inserts new section info at the MRU front, reusing an unused entry or evicting the least-recently-used active entry.

## Control Flow

`find` first calls `cacheNeedsReset`. If the dynamic loader's add/remove counters changed, or if the MRU list is empty, lookup fails. Otherwise it walks the MRU list and checks whether `targetAddr` lies in each cached `[LowPC, HighPC)` range. On a hit, it moves the entry to the MRU front if needed, copies `Info` into `*CBData->sects`, and returns true.

`add` takes an entry from `Unused` when available. If the cache is full, it traverses to the tail of the active list, detaches that least-recently-used entry, overwrites it with the new `UnwindInfoSections`, and pushes it onto the MRU front.

`cacheNeedsReset` compares `dl_phdr_info::dlpi_adds` and `dlpi_subs` with static last-seen values. A change invalidates the whole cache by rebuilding the unused list through `resetCache`.

## Dependencies

- Includes `config.h` and `<limits.h>`.
- Depends on ELF/dynamic-loader types and libunwind callback data that are not defined in this file: `dl_phdr_info`, `dl_iterate_cb_data`, and `UnwindInfoSections`.
- Uses `_LIBUNWIND_DEBUG_FRAMEHEADER_CACHE` to enable trace logging through `_LIBUNWIND_LOG`/`_LIBUNWIND_LOG0`.
- Assumes the caller is running inside `dl_iterate_phdr`, whose loader lock supplies synchronization.

## Integration Points

- Intended for use by the ELF local-address-space path that discovers unwind info sections for a target PC.
- Works with `dl_iterate_phdr` callback data: reads `targetAddr`, writes `sects`, and receives `dl_phdr_info` counters.
- Feeds later `.eh_frame_hdr`, `.eh_frame`, and compact unwind lookup by returning cached `UnwindInfoSections`.
- Complements `EHHeaderParser.hpp` and `DwarfParser.hpp` by caching where unwind metadata lives, not parsing the metadata itself.

## Risks

- The file explicitly states the cache should only be used inside a `dl_iterate_phdr` callback; outside that context there is no internal synchronization.
- The cache invalidates wholesale on loader-counter changes. This is simple but can discard useful entries after any DSO load/unload.
- Static `LastAdds` and `LastSubs` are process-global state; multiple cache instances would still share invalidation counters.
- Tail eviction is O(8), which is acceptable for the fixed size but would matter if capacity grew without changing data structure.
- Range matching depends on accurate `dso_base` and `text_segment_length` in `UnwindInfoSections`.

## Test/Build Signals

- Unit-style tests should cover reset on first `dl_iterate_phdr` callback, hit, miss, MRU promotion, insertion into unused entries, and LRU eviction after eight entries.
- Dynamic-loader integration tests should load or unload a DSO and verify cache invalidation through changed `dlpi_adds`/`dlpi_subs`.
- Debug builds with `_LIBUNWIND_DEBUG_FRAMEHEADER_CACHE` should show reset, hit, miss, add, and evict traces.
- Build coverage is primarily ELF-oriented and depends on availability of `dl_iterate_phdr`-style metadata.
