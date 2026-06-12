# Research: sources/linux/fs/ntfs3/bitmap.c

## Purpose
This file implements ntfs3 bitmap-window allocation support for cluster and MFT bitmap management. It tracks free extents in red-black trees, scans on-disk bitmap windows, marks ranges free/used, finds allocation candidates, extends bitmaps, handles trim/discard, and provides little-endian bitmap bit operations.

## Important APIs/Data Structures
Public APIs include `ntfs3_init_bitmap`, `ntfs3_exit_bitmap`, `wnd_init`, `wnd_close`, `wnd_set_free`, `wnd_set_used`, `wnd_set_used_safe`, `wnd_is_free`, `wnd_is_used`, `wnd_find`, `wnd_extend`, `wnd_zone_set`, `ntfs_trim_fs`, `ntfs_bitmap_set_le`, `ntfs_bitmap_clear_le`, and `ntfs_bitmap_weight_le`. `struct e_node` stores one free extent in two RB trees: one keyed by start and one by length.

## Control Flow
Initialization creates an extent cache and `wnd_init` allocates per-window free counters, then `wnd_rescan` reads bitmap blocks through `wnd_map`, counts zero bits, and builds free extents. Mutations update the on-disk buffer, per-window free counts, total zero count, and cached extent trees. `wnd_find` first tries cached extents and hints, avoids the protected zone, then falls back to scanning bitmap windows. Optional marking converts the found range to used immediately. Extension grows the per-window counter array, clears new bits on disk, and adds a free extent. Trim scans free ranges and calls discard for ranges meeting `minlen`.

## Dependencies
The file depends on buffer heads, block mapping through the bitmap run tree, NTFS block I/O helpers, RB trees, kmem caches, bit scanning, and `bitfunc.c` helpers.

## Integration Points
Cluster allocation in `attrib.c` and broader ntfs3 free-space management use `wnd_find`, `wnd_set_used`, and `wnd_set_free`. Mount/init and module teardown call the cache lifecycle functions. FITRIM support routes through `ntfs_trim_fs`.

## Risks
Free-space cache and on-disk bitmap state must stay synchronized. When the extent cache reaches `NTFS_MAX_WND_EXTENTS`, it degrades to partial or stale-cache states and must safely fall back to bitmap scans. Zone exclusion can hide free clusters from allocation. Buffer read failures may cause conservative no-space behavior. Little-endian bitmap helpers must be correct across word sizes.

## Test/Build Signals
Tests should cover full rescan, fragmented bitmaps, cache limit behavior, allocation with hints, zone exclusion, mark-as-used mode, free/used range checks, safe marking over partially used ranges, bitmap extension, trim accounting, and 32-bit versus 64-bit bitmap word operations.
