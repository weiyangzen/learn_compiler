# Research: sources/linux/fs/erofs/zmap.c

## Purpose

This file maps compressed EROFS logical file offsets to physical compressed extents. It decodes legacy full indexes, compact indexes, and newer extent records; handles fragments and inline tailpacking; computes compressed and decompressed lengths; validates algorithm and size constraints; and exposes iomap reporting for fiemap-style queries.

## Important APIs/Data Structures

- `struct z_erofs_maprecorder` tracks the current lcluster decode state: inode, map, lcn, lcluster type, head type, cluster offset, deltas, physical block, compressed block count, next packed offset, and format flags.
- `z_erofs_map_blocks_iter()` is the main exported mapping routine for compressed files.
- `z_erofs_fill_inode()` lazily reads and publishes per-inode compression header fields such as `z_advise`, `z_lclusterbits`, algorithm types, fragment offset, inline data size, and extent count.
- `z_erofs_map_blocks_fo()` handles full and compact lcluster index formats.
- `z_erofs_map_blocks_ext()` handles extent-record mappings, including compact extent encodings and 48-bit physical starts.
- `z_erofs_iomap_report_ops` exports `.iomap_begin` for mapping reports.

## Control Flow

- `z_erofs_map_blocks_iter()` traces entry, handles post-EOF unmapped ranges, lazily initializes inode compression metadata, selects extent or lcluster mapping format, then runs a sanity check.
- Full lcluster indexes are decoded by `z_erofs_load_full_lcluster()`, which reads `struct z_erofs_lcluster_index` entries and distinguishes head and non-head records.
- Compact lcluster indexes are decoded by `z_erofs_load_compact_lcluster()`, which unpacks bit fields, handles 2-byte and 4-byte amortized formats, derives deltas, and reconstructs physical block numbers.
- Non-head records use `z_erofs_extent_lookback()` to walk backward to the owning head lcluster.
- `z_erofs_get_extent_compressedlen()` determines compressed physical length from big-pcluster counters or adjacent index records.
- `z_erofs_get_extent_decompressedlen()` walks forward until the next head lcluster or EOF to produce full logical length when fiemap/readmore requires it.
- Tail paths mark maps as metadata inline data, packed fragments, or normal physical pclusters, then assign the compression algorithm format.
- `z_erofs_iomap_begin_report()` converts EROFS mapping flags into `struct iomap` results for reporting.

## Dependencies

- On-disk structure definitions and feature helpers from EROFS internals, including lcluster indexes, map headers, extent records, feature flags, and inode location helpers.
- Metadata buffer APIs such as `erofs_read_metabuf()`, `erofs_unmap_metabuf()`, and block offset/position helpers.
- Compression algorithm constants consumed later by `zdata.c`.
- Kernel unaligned access helpers and EROFS tracepoints.

## Integration Points

- `zdata.c` depends on this file to produce `erofs_map_blocks` values before it attaches folios to pclusters or submits I/O.
- Fiemap/iomap users access compressed mapping reports through `z_erofs_iomap_report_ops`.
- `super.c` and inode-loading code provide superblock features and inode fields that determine whether compact, full, extent, fragment, metabox, or tailpacking paths apply.
- Fragment and ztailpacking offsets computed here are consumed by `zdata.c` to read from packed inode data or inline metadata.

## Risks

- Compact-index bit decoding is dense and corruption-sensitive. Incorrect delta or block-count handling can map logical data to the wrong physical compressed block.
- Lazy inode initialization uses `EROFS_I_Z_INITED_BIT` and memory barriers; publishing incomplete compression fields would break concurrent readers.
- Big-pcluster features must agree between superblock and per-inode flags; inconsistent images are rejected as corruption.
- Physical address overflow is explicitly checked against 48-bit block addressing. Relaxing this check could accept invalid images.
- Fragment and ztailpacking paths use special EOF lcluster behavior, so off-by-one errors around EOF can produce wrong inline lengths or cross-block metadata reads.

## Test/Build Signals

- Build signal: compile with compressed EROFS enabled and tracepoints available.
- Mapping tests should cover full indexes, compact 2-byte/4-byte indexes, extent records, big pclusters, plain/shifted/interlaced records, fragments, ztailpacking, metabox-backed metadata, and post-EOF ranges.
- Fiemap tests should verify holes, fragments, mapped physical addresses, and EOF lengths do not loop indefinitely.
- Corruption tests should cover invalid lcluster types, bogus lookback distances, bad CBLKCNT records, unknown algorithms, inconsistent available algorithms, oversized pclusters, and 48-bit physical overflow.
