# Research: sources/linux/fs/btrfs/lzo.c

## Purpose
This file implements Btrfs LZO compression and decompression. It defines the on-disk/in-memory compressed extent segment format, manages per-compression workspaces, compresses file data into compressed bios, decompresses compressed bios into pages, and handles inline LZO decompression.

## Important APIs/Data Structures
- Public workspace APIs are `lzo_alloc_workspace()` and `lzo_free_workspace()`.
- Public compression APIs are `lzo_compress_bio()`, `lzo_decompress_bio()`, `lzo_decompress()`, and the exported `btrfs_lzo_compress` level descriptor.
- `struct workspace` holds LZO working memory, decompressed buffer, compressed buffer, and a list node.
- `LZO_LEN` is the 4-byte little-endian length field used for the total compressed length and each segment length.
- Helper functions include `write_and_queue_folio()`, `copy_compressed_data_to_bio()`, `get_current_folio()`, and `copy_compressed_segment()`.

## Control Flow
Workspace allocation creates a zeroed workspace, allocates LZO compression memory and two worst-case sector-sized buffers, and returns the embedded list node. Freeing releases all buffers and the workspace object.

`lzo_compress_bio()` allocates an output compressed folio, reserves the first 4 bytes for the total compressed length, then walks the input file range one sector at a time. Each sector is compressed with `lzo1x_1_compress()`, copied to the output bio with a segment header, padded when needed so the next segment header does not cross a sector boundary, and rejected with `-E2BIG` if compression grows too much. At the end it writes the total compressed size into the first header.

`lzo_decompress_bio()` reads the total length from the first folio, validates it against the bio size and maximum compressed extent length, then iterates segments. It reads each segment length, validates workspace bounds, copies the compressed payload across folios, calls `lzo1x_decompress_safe()`, and forwards decompressed bytes to Btrfs page output until the requested data is satisfied.

`lzo_decompress()` handles inline extents, which are expected to contain one segment. It validates the total length and segment length, decompresses to one sector, copies to the destination folio, and zero-fills/report-errors if output ends early.

## Dependencies
The file depends on Linux LZO APIs, folio and bio helpers, highmem-safe local mappings, allocation helpers, and unaligned little-endian accessors. Btrfs dependencies include compression workspace management, compressed bio structures, sector/min-folio sizing, inode/root/fs_info helpers, compressed folio allocation/freeing, filemap folio lookup for compression input, and decompressed-page copy helpers.

## Integration Points
- The Btrfs compression framework uses these functions for the LZO algorithm implementation and reads `btrfs_lzo_compress` for supported/default levels.
- Writeback compression paths pass a `compressed_bio` into `lzo_compress_bio()` and submit the resulting compressed folios through the compressed I/O pipeline.
- Read completion for compressed extents calls `lzo_decompress_bio()` to populate inode pages.
- Inline extent read paths call `lzo_decompress()` for single-segment compressed items.
- Error messages integrate with `messages.h` to identify root, inode, offset, and corrupt length fields.

## Risks
- Segment headers must never cross sector boundaries; padding and assertions enforce this format invariant.
- Length fields are untrusted on decompression; missing validation can overrun workspace buffers or accept corrupt compressed extents.
- Compression must not let output grow beyond the original range or maximum compressed extent; `-E2BIG` is used to fall back.
- Folio ownership is subtle: folios queued into a bio are freed by bio end I/O, while unqueued folios must be freed locally on error.
- The code assumes each segment represents at most one sectorsize of uncompressed data.
- Inline decompression treats short output as an error after zero-filling the remaining destination range.

## Test/Build Signals
- Build coverage requires LZO support and Btrfs compression code.
- Compression tests should cover highly compressible data, incompressible fallback through `-E2BIG`, multi-sector extents, folio boundary transitions, and padding before sector ends.
- Decompression tests should cover valid multi-segment bios, inline extents, corrupted total length, oversized segment length, malformed LZO payloads, and early output termination.
- Large-folio/subpage configurations should be tested because offset calculations use Btrfs min folio size and sectorsize separately.
