# Research: sources/linux/fs/xfs/libxfs/xfs_rtbitmap.c

## Purpose
`xfs_rtbitmap.c` implements realtime allocator bitmap and summary-file operations shared by kernel and userspace libxfs. It verifies realtime bitmap/summary buffers, reads and caches bitmap/summary blocks, searches bitmap bit ranges, modifies allocation bits and summary counters, frees realtime extents, queries free ranges, computes file geometry, and initializes realtime bitmap/summary files.

## Important APIs and Data Structures
- Buffer ops: `xfs_rtbuf_ops`, `xfs_rtbitmap_buf_ops`, and `xfs_rtsummary_buf_ops`.
- Buffer cache helpers: `xfs_rtbuf_cache_relse`, `xfs_rtbitmap_read_buf`, and `xfs_rtsummary_read_buf`.
- Bitmap scanning and checking: `xfs_rtfind_back`, `xfs_rtfind_forw`, `xfs_rtcheck_range`, and debug-only `xfs_rtcheck_alloc_range`.
- Bitmap and summary mutation: `xfs_rtmodify_range`, `xfs_rtmodify_summary`, `xfs_rtget_summary`, and `xfs_rtfree_range`.
- Public free/query APIs: `xfs_rtfree_extent`, `xfs_rtfree_blocks`, `xfs_rtalloc_query_range`, `xfs_rtalloc_query_all`, and `xfs_rtalloc_extent_is_free`.
- Geometry and creation APIs: `xfs_rtbitmap_rtx_per_rbmblock`, `xfs_rtbitmap_blockcount_len`, `xfs_rtbitmap_blockcount`, `xfs_rtsummary_blockcount`, `xfs_rtfile_initialize_blocks`, `xfs_rtbitmap_create`, and `xfs_rtsummary_create`.

## Control Flow
Most operations construct `struct xfs_rtalloc_args` with mount, transaction, realtime group, and cached buffers. Read helpers map a bitmap or summary file offset through `xfs_bmapi_read`, read the backing device buffer with the correct verifier, validate realtime-group ownership when present, and cache the buffer. Bitmap searches scan partial words and full words, moving across bitmap blocks as needed. Range modification sets or clears bits, logging only changed byte ranges. Freeing an extent marks bits free, finds the full free extent around the freed range, subtracts old summary fragments, adds the merged free summary record, and updates superblock free-extent accounting.

## Dependencies
The file depends on realtime group metadata, inode bmap reads/writes, transaction buffer logging, buffer verifiers and checksums, mount geometry, extent busy tracking, superblock accounting, and health marking. It pairs with `xfs_rtbitmap.h` for unit conversion and bitmap/summary word accessors.

## Integration Points
Realtime allocation and free paths use these functions to maintain the bitmap and summary inodes. Growfs or realtime-group initialization uses `xfs_rtfile_initialize_blocks` and creation helpers to allocate and initialize file contents. Query APIs expose free realtime extents to scrub, repair, or allocation scanners. When realtime groups are enabled, buffer headers carry magic, owner inode, block number, LSN, and UUID, and freed blocks are inserted into extent-busy tracking.

## Risks
Bitmap bit arithmetic spans word and buffer boundaries, making off-by-one errors high impact. Summary updates must match bitmap state exactly or allocation decisions can become stale. Pre-rtgroup and rtgroup formats differ in header presence, byte order, and file sequence handling. `xfs_rtfree_blocks` requires alignment to realtime extent size and rejects misaligned inputs. Zoned filesystems short-circuit several bitmap geometry/query operations.

## Test and Build Signals
Build coverage requires `CONFIG_XFS_RT` for the full implementation. Runtime tests should exercise verifier failures, cached buffer reuse and release, forward/backward scans across word and block boundaries, range modification logging, free-range summary merging, aligned and misaligned block frees, query-all free extent enumeration, rtgroup header initialization, and legacy pre-rtgroup bitmap creation.
