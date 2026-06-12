# Research: sources/linux/tools/perf/util/maps.c

## Purpose
`maps.c` implements the reference-counted collection of `struct map` entries for a thread or kernel address space. It stores maps in dynamically sized arrays, supports sorted address/name search, handles overlaps by splitting or replacing mappings, and integrates unwinder address-space state.

## Important APIs/Data Structures
- `struct maps` contains a lock, address-sorted and optional name-sorted map arrays, owning machine pointer, optional unwind/libdw state, refcount, counts, sort flags, and cached name-search index.
- `maps__new/get/put()` manage collection lifetime.
- `maps__insert()`, `maps__remove()`, `maps__fixup_overlap_and_insert()`, `maps__merge_in()`, and `maps__copy_from()` mutate contents.
- `maps__find()`, `maps__find_by_name()`, `maps__find_symbol()`, `maps__find_symbol_by_name()`, and `maps__find_ams()` resolve addresses and symbols.
- Iteration and printing are exposed through `maps__for_each_map()`, `maps__remove_maps()`, and `maps__fprintf()`.

## Control Flow
Maps are appended first, with sort flags updated opportunistically. Searches require sorted arrays: if a reader observes unsorted address or name arrays, it drops the read lock, sorts under the write lock, and retries. Address searches use `bsearch()` over sorted intervals; name searches use a cached index and a sorted name array, with linear fallback on allocation failure.

Overlap insertion sorts by address, finds the first map ending after the new map starts, and walks overlapping entries. Existing maps may be cloned into before/after fragments, removed, replaced, or combined with the new map so the final array remains non-overlapping.

Destruction releases every retained map reference from both arrays, frees arrays, finishes unwind access, and invalidates libdw state where configured.

## Dependencies
- Uses `map.h`, `dso.h`, `thread.h`, `rwsem.h`, `unwind.h`, `unwind-libdw.h`, and UI/debug helpers.
- Uses `internal/rc_check.h` for checked reference access.
- Optional fields are compiled under `HAVE_LIBUNWIND_SUPPORT` and `HAVE_LIBDW_SUPPORT`.

## Integration Points
- `machine.c` uses machine kernel maps and thread maps for all event-derived address spaces.
- `map.c` depends on `maps__machine()` through kernel-map relationships.
- `mem-info.c`, branch resolution, callchains, and lock contention all consume resolved maps from this collection.
- Unwind preparation and DWFL invalidation keep external unwinder state aligned with map mutations.

## Risks
- The locking note documents a race between sorting and insertion that should not livelock in practice but can force retries.
- Callbacks in `maps__for_each_map()` can mutate maps unsafely; the loop reloads array pointers defensively but may skip or repeat entries.
- Overlap repair is complex and must preserve pgoff translation when splitting maps.
- Name-sorted arrays duplicate map references and must remain in sync with removals and replacements.

## Test/Build Signals
- Tests should cover sorted/unsorted insertion, address lookup, name lookup cache hits, remove paths, copy-from, merge-in, and overlap cases where new maps cover, split, or are split by existing maps.
- Refcount tests should verify map references from address and name arrays.
- Build coverage should include libunwind/libdw enabled and disabled.
