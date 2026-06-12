# Research: sources/linux/fs/jffs2/read.c

## Purpose
`read.c` provides data-node and inode-range read helpers. It validates raw inode node CRCs, reads compressed or uncompressed node payloads from flash, decompresses data when necessary, and fills file holes with zeroes while walking the inode fragment tree.

## Important APIs And Data Structures
- `jffs2_read_dnode()` reads a single `struct jffs2_full_dnode` into a caller buffer for a requested subrange.
- `jffs2_read_inode_range()` reads a logical byte range from an inode by traversing `f->fragtree`.
- Uses `struct jffs2_raw_inode`, `struct jffs2_full_dnode`, `struct jffs2_node_frag`, `struct jffs2_inode_info`, and `struct jffs2_sb_info`.

## Control Flow
`jffs2_read_dnode()` allocates a raw inode header, reads it from `ref_offset(fd->raw)`, verifies `node_crc`, handles the historic zero-compression size swap bug, and checks that the requested offset and length fit the node. Zero-compressed nodes are satisfied with `memset()`.

For non-zero data, the function chooses direct output for whole uncompressed reads, otherwise allocates a compressed read buffer. Compressed partial reads allocate a full decompressed buffer, verify `data_crc`, call `jffs2_decompress()`, then copies the requested range into the caller buffer.

`jffs2_read_inode_range()` looks up the first overlapping fragment, loops until the requested end offset, fills missing frag gaps with zeroes, skips explicit hole fragments with `frag->node == NULL`, and calls `jffs2_read_dnode()` for data fragments.

## Dependencies
- Uses `jffs2_flash_read()` from the OS/flash abstraction.
- Uses `jffs2_decompress()` and compressor IDs from `compr.h`.
- Uses CRC32 from Linux and fragment helpers from `nodelist.h`.

## Integration Points
- Consumed by file/page read paths declared in `os-linux.h`.
- Depends on `readinode.c` having built a correct `f->fragtree`.
- Shares compression semantics with `write.c`, which creates the compressed raw inode nodes.

## Risks
- Partial compressed reads require allocation of both compressed and decompressed buffers; memory pressure can turn reads into `-ENOMEM`.
- If a fragment tree points to a bad raw node, read errors zero only the current read span before returning the error.
- The code trusts fragment offsets enough to compute node-relative offsets; corrupt in-core fragment metadata can produce invalid requests.
- CRC failures return `-EIO`, so callers need to handle media corruption distinctly from holes.

## Test And Build Signals
- Tests should cover uncompressed full reads, uncompressed partial reads, compressed full and partial reads, zero-compressed hole nodes, fragment holes, and CRC mismatch paths.
- Build coverage needs compressor combinations matching `compr.h` and the configured JFFS2 compressors.
- Runtime signals include warnings for short reads, node CRC mismatch, data CRC mismatch, and decompressor failures.
