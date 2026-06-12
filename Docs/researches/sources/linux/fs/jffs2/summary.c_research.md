# Research: sources/linux/fs/jffs2/summary.c

## Purpose
`summary.c` implements JFFS2 summary support. It collects compact descriptions of nodes written or scanned in an eraseblock, writes a summary node near the block end, and uses summary nodes at mount time to rebuild refs faster than a full block scan.

## Important APIs And Data Structures
- Lifecycle: `jffs2_sum_init()` and `jffs2_sum_exit()`.
- Collection: `jffs2_sum_add_inode_mem()`, `jffs2_sum_add_dirent_mem()`, optional xattr/xref adders, `jffs2_sum_add_padding_mem()`, and `jffs2_sum_add_kvec()`.
- State control: `jffs2_sum_reset_collected()`, `jffs2_sum_disable_collecting()`, `jffs2_sum_is_disabled()`, and `jffs2_sum_move_collected()`.
- Mount fast path: `jffs2_sum_scan_sumnode()` and `jffs2_sum_process_sum_data()`.
- Write path: `jffs2_sum_write_sumnode()` and `jffs2_sum_write_data()`.
- Uses `struct jffs2_summary` and the memory/on-flash summary record layouts declared in `summary.h`.

## Control Flow
Collection stores linked `union jffs2_sum_mem` entries and maintains `sum_size`, `sum_num`, and padding totals. Scans add memory summaries from parsed raw nodes; writes add summaries from outgoing `kvec` data.

When scanning, `jffs2_sum_scan_sumnode()` validates the summary header CRC, node CRC, total length, and summary payload CRC. It handles a summarized cleanmarker, then `jffs2_sum_process_sum_data()` iterates summary entries and rebuilds inode caches, dirent scan lists, xattr temp objects, and raw-node refs. Unsupported compatible entries reset accounting and ask the scanner to fall back to a full scan.

When writing, `jffs2_sum_write_sumnode()` temporarily drops `erase_completion_lock`, preallocates a ref, computes data/info/pad sizes, and calls `jffs2_sum_write_data()`. The write helper serializes memory entries into flash-format entries, appends a `jffs2_sum_marker`, computes CRCs, writes via `jffs2_flash_writev()`, and links the summary node ref. Failed summary writes are non-fatal and disable summary collection for that block.

## Dependencies
- Includes `nodelist.h` and `debug.h`.
- Uses CRC32, MTD-backed flash writes, raw-node ref linking, inode-cache creation, dirent allocation, xattr setup/allocation, and dirty-space scanning.
- Depends on `jffs2_scan_classify_jeb()` from `scan.c` to classify blocks after summary processing.

## Integration Points
- `scan.c` calls summary scan/add/move helpers during mount scanning.
- `nodemgmt.c` reserves room for summaries and triggers summary writing when `nextblock` lacks enough room.
- `wbuf.c` and `writev.c` call `jffs2_sum_add_kvec()` as nodes are written.
- `summary.h` compiles these APIs to no-ops when `CONFIG_JFFS2_SUMMARY` is disabled.

## Risks
- Summary records omit explicit dirty-space ranges; `sum_link_node_ref()` infers gaps as dirty space.
- Oversized summaries, negative pad sizes, unknown node types, or write failures disable summary without failing the filesystem, so performance may silently fall back.
- Correctness depends on matching memory and flash record sizes and advancing the summary pointer by exact variable-length dirent sizes.
- Summary scanning links inode and dirent refs as `REF_UNCHECKED`; later inode reads still need full validation.

## Test And Build Signals
- Build coverage should include summary with and without xattr support.
- Tests should mount images with valid summaries, corrupt header/node/data CRCs, unsupported compatible summary entries, oversized summaries, and summary write failures.
- Runtime signals include `dbg_summary()` traces, warning on summary CRC errors, and warning on free space remaining after a summarized eraseblock.
