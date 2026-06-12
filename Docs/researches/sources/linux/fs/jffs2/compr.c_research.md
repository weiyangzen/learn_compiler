# Research: sources/linux/fs/jffs2/compr.c

## Purpose
Implements the central JFFS2 compression registry, compression selection policy, decompression dispatch, and compressor module init/exit sequencing.

## Important APIs/data structures
- `jffs2_compress()` chooses how a write payload is stored and returns the on-flash compression type.
- `jffs2_decompress()` expands a compressed raw inode payload by dispatching to the registered backend.
- `jffs2_register_compressor()` / `jffs2_unregister_compressor()` maintain the global priority-ordered compressor list.
- `jffs2_compressor_list`, `jffs2_compressor_list_lock`, and `jffs2_compression_mode` are the main shared state.
- Per-compressor statistics and the `none_stat_*` counters track compressed, decompressed, and uncompressed blocks.

## Control flow
Compression first resolves mount override policy versus the global default. Priority mode asks `jffs2_selected_compress()` to use the first usable compressor in list order. Size and favour-LZO modes run each enabled compressor, compare output sizes with `jffs2_is_best_compression()`, then detach the winning backend buffer. Force modes request a specific compressor. If all compressors fail or compression is disabled, the input buffer is stored as `JFFS2_COMPR_NONE`.

Decompression special-cases `JFFS2_COMPR_NONE` as a copy and `JFFS2_COMPR_ZERO` as a memset, then searches the registered list by compression id. Compressor init registers zlib, rtime, Rubin variants, and LZO in a fixed sequence with reverse cleanup on failure.

## Dependencies
- Includes `compr.h`, which pulls in JFFS2 inode/superblock state and the compressor struct contract.
- Uses Linux list, spinlock, slab allocation, logging, and errno conventions.
- Calls backend init/exit functions provided by `compr_zlib.c`, `compr_lzo.c`, `compr_rtime.c`, and `compr_rubin.c` when their configs enable them.

## Integration points
- Write paths and GC call `jffs2_compress()` before writing `jffs2_raw_inode` data.
- Read paths call `jffs2_decompress()` according to the compression byte stored on flash.
- Superblock/module setup calls `jffs2_compressors_init()` and `jffs2_compressors_exit()`.
- Mount options in `struct jffs2_sb_info` can override the global compression mode.

## Risks
- The global compressor list is protected by a spinlock, but backend compression runs after incrementing `usecount` and dropping the lock; unregister logic relies on `usecount` being correct.
- Size-selection mode stores reusable buffers in compressor objects, so allocation failure or stale buffer ownership bugs can affect later writes.
- Force modes can silently fall back to uncompressed storage if the requested backend is unavailable.
- Decompression id compatibility logic masks old non-zero `usercompr` bits only for older known ids.

## Test/build signals
- Kconfig symbols for JFFS2 compression backends determine which init stubs are real.
- Useful runtime signals are warnings about unavailable compression types, backend decompressor failures, and allocation failures.
- Build coverage should include `CONFIG_JFFS2_ZLIB`, `CONFIG_JFFS2_LZO`, `CONFIG_JFFS2_RTIME`, `CONFIG_JFFS2_RUBIN`, and the default compression mode options.
