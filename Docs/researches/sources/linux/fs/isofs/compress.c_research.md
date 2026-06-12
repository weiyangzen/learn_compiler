# Research: sources/linux/fs/isofs/compress.c

## Purpose
This file implements transparent decompression for zisofs compressed files stored on ISO9660/Rock Ridge media. It supplies address-space operations that inflate compressed blocks into page-cache pages on demand.

## Important APIs and Data Structures
The exported objects are `zisofs_aops`, `zisofs_init`, and `zisofs_cleanup`. A global `zisofs_zlib_workspace` plus `zisofs_zlib_lock` serialize zlib use and avoid runtime workspace allocation failures. `zisofs_sink_page` absorbs decompressed output for pages that were not cached. The main helpers are `zisofs_uncompress_block`, `zisofs_fill_pages`, and `zisofs_read_folio`.

## Control Flow
`zisofs_read_folio` computes the compressed block containing the requested folio, allocates a page pointer array, optionally grabs neighboring cache pages for readahead-like filling, and calls `zisofs_fill_pages`. `zisofs_fill_pages` reads compressed-block pointer entries from the file header, then calls `zisofs_uncompress_block` for each compressed chunk. `zisofs_uncompress_block` reads compressed data blocks first, then under the zlib mutex inflates into target pages or the sink page, marks completed pages uptodate, and returns bytes produced. Initialization vmallocs the zlib workspace; cleanup frees it.

## Dependencies
The file depends on zlib inflate APIs, buffer-head reads through `isofs_bread` and `isofs_get_blocks`, page cache helpers, `isofs.h`, and `zisofs.h`.

## Integration Points
`inode.c` selects `zisofs_aops` for regular files whose Rock Ridge `ZF` entry marks them as `isofs_file_compressed`. `rock.c` parses that `ZF` metadata and fills `i_format_parm` with header and compression block size parameters.

## Risks
Compressed block offsets and sizes come from disk metadata and must be validated carefully to avoid overreads or corrupt output. zlib serialization limits concurrency. The code must correctly unlock and release both the requested folio and opportunistic pages on all error paths.

## Test and Build Signals
Requires `CONFIG_ZISOFS`. Tests should mount zisofs images, read compressed files across compressed-block boundaries, exercise EOF partial pages, corrupt block pointer tables, empty compressed blocks, and memory allocation failures.
