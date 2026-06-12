# Research: sources/linux/fs/btrfs/zlib.c

## Purpose
`zlib.c` implements Btrfs zlib compression and decompression backends. It manages zlib workspaces, compresses filemap data into compressed bios, decompresses compressed bios back into destination pages, and supports single-sector inline decompression.

## Important APIs/Data Structures
- `struct workspace` stores the zlib `z_stream`, a temporary buffer, buffer size, list linkage, and selected compression level.
- `zlib_get_workspace()`, `zlib_alloc_workspace()`, and `zlib_free_workspace()` integrate with the generic Btrfs compression workspace pool.
- `need_special_buffer()` detects s390 zlib hardware acceleration requirements and chooses a larger input buffer when folio size is too small.
- `copy_data_into_buffer()` copies filemap folio contents into the workspace buffer for the hardware-accelerated path.
- `zlib_compress_bio()` reads filemap folios, streams data through zlib deflate, and adds compressed output folios to `cb->bbio.bio`.
- `zlib_decompress_bio()` inflates a compressed bio and writes decompressed data through `btrfs_decompress_buf2page()`.
- `zlib_decompress()` handles a small compressed extent into one destination folio, zero-filling on short output.
- `btrfs_zlib_compress` advertises supported compression levels 1 through 9 and the default level.

## Control Flow
Workspace allocation reserves zlib stream memory large enough for deflate or inflate and allocates a temporary buffer. On s390 hardware-accelerated zlib, the buffer is at least `ZLIB_DFLTCC_BUF_SIZE` unless Btrfs minimum folio size is already large enough; otherwise it uses the filesystem sector size.

The compression path initializes deflate with the requested level, allocates an output folio, and then loops until all input bytes are consumed. Input comes either from a copied workspace buffer or from kmap-local filemap folios. Output is written into compression folios and added to the bio when full. The function aborts with `-E2BIG` if compression expands past useful thresholds or cannot add folios, and finishes the stream with `Z_FINISH` before queuing the final partial folio.

The bio decompression path maps the first compressed folio, optionally skips the zlib wrapper when the stream can be treated as raw deflate without preset dictionary, initializes inflate, repeatedly inflates into the workspace buffer, and flushes output into destination pages. It advances through compressed bio folios as input is exhausted.

The single-folio decompression path inflates one bounded input buffer into the workspace buffer, copies the expected bytes to the destination folio, and reports `-EIO` plus zero-fill if output length is short.

## Dependencies
The file depends on Linux zlib/zutil, folio/page mapping, bio, slab/vmalloc-style allocation, scheduler, and refcount headers. Local dependencies include Btrfs inode wrappers, compression helpers, filesystem sector/min-folio sizing, and subpage support.

## Integration Points
- Generic Btrfs compression code obtains and returns workspaces through the zlib workspace functions and calls the compress/decompress entry points.
- Compressed writeback supplies `struct compressed_bio`, whose embedded `btrfs_bio`, inode, start, len, and output bio are consumed by this backend.
- Filemap access uses `btrfs_compress_filemap_get_folio()` and `btrfs_calc_input_length()`.
- Output pages are allocated and freed through `btrfs_alloc_compr_folio()` and `btrfs_free_compr_folio()`.
- Decompression completion uses `btrfs_decompress_buf2page()` to scatter output into the original compressed-bio target range.

## Risks
- All kmap-local mappings and folio references must be released on every error path; compression keeps `data_in` and `in_folio` state across loop iterations.
- `zlib_deflateEnd()`/`zlib_inflateEnd()` must match successful stream initialization to avoid leaking zlib state.
- Compression must reject output that is not smaller than input; otherwise Btrfs could store expanded compressed extents.
- Hardware-accelerated zlib needs the special buffer path to preserve performance and avoid assuming input folios are large enough.
- Raw-deflate header skipping in decompression depends on exact zlib header validation and must not be applied to streams with preset dictionaries.
- Single-sector decompression must zero-fill short output so callers do not consume uninitialized bytes.

## Test/Build Signals
- Build signals include successful linkage against kernel zlib APIs and generic compression prototypes.
- Compression tests should cover levels 1 through 9, incompressible input returning `-E2BIG`, multi-folio input, final partial output folio, and bio-add failure behavior.
- Decompression tests should cover wrapped zlib streams, raw-deflate optimization, multi-folio compressed bios, corrupted streams returning `-EIO`, short output zero-fill, and empty/missing folio `-EINVAL`.
- Architecture-sensitive coverage should include the s390 `zlib_deflate_dfltcc_enabled()` special-buffer path when available.
