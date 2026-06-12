# Research: sources/linux/fs/omfs/omfs_fs.h

## Purpose
This header defines the OMFS on-disk format constants and packed-layout structure shapes used by the implementation. It documents magic values, type tags, layout offsets, size limits, superblock/root/inode headers, directory/file inode data, and file extent records.

## Important APIs and Data Structures
- Magic and type constants: `OMFS_MAGIC`, `OMFS_IMAGIC`, `OMFS_DIR`, `OMFS_FILE`, `OMFS_INODE_NORMAL`, `OMFS_INODE_CONTINUATION`, and `OMFS_INODE_SYSTEM`.
- Size/layout constants: `OMFS_NAMELEN`, `OMFS_DIR_START`, `OMFS_EXTENT_START`, `OMFS_EXTENT_CONT`, `OMFS_XOR_COUNT`, `OMFS_MAX_BLOCK_SIZE`, `OMFS_MAX_CLUSTER_SIZE`, and `OMFS_MAX_BLOCKS`.
- `struct omfs_super_block` represents block 0 metadata, including root-block location, block count, magic, block size, mirror count, and system block size.
- `struct omfs_header` is the common per-system-block header with self pointer, body size, CRC, version, type, magic, and XOR check byte.
- `struct omfs_root_block` records root directory, bitmap location, cluster size, mirror count, and volume name.
- `struct omfs_inode` stores parent/sibling links, ctime, type, name, and file size.
- `struct omfs_extent_entry` and `struct omfs_extent` define extent table entries and continuation chains.

## Control Flow
- Mount code casts block 0 to `struct omfs_super_block`, then reads the root block as `struct omfs_root_block`.
- Inode load/writeback casts system blocks to `struct omfs_inode` and updates the embedded `struct omfs_header`.
- Directory code starts bucket arrays at `OMFS_DIR_START` inside an inode block.
- File code starts the first extent table at `OMFS_EXTENT_START` and continuation extent tables at `OMFS_EXTENT_CONT`.

## Dependencies
- Uses Linux fixed-width big-endian integer types such as `__be64`, `__be32`, and `__be16`.
- Consumers must perform endian conversion with `be*_to_cpu()` and `cpu_to_be*()`.
- Layout assumes the compiler's structure layout matches the on-disk format represented by the explicit fill fields.

## Integration Points
- `inode.c` validates magic values, size limits, root block fields, and checksum header contents.
- `dir.c` reads/writes `i_name`, `i_sibling`, `i_parent`, and `h_self`.
- `file.c` reads/writes extent tables and extent entries.
- `bitmap.c` relies on root-block bitmap location and block-count limits initialized from these structures.

## Risks
- Structures are not annotated with `__packed`; correctness depends on fill fields and natural alignment matching the disk layout on supported architectures.
- All multi-byte values are big-endian. Missing conversions can cause subtle mount or allocation corruption.
- Fixed offsets such as `OMFS_DIR_START` and `OMFS_EXTENT_START` must remain consistent with `struct omfs_inode` layout.
- `OMFS_NAMELEN` is 256 and names are stored inline; callers must enforce length limits and zero-fill to avoid stale on-disk name bytes.

## Test and Build Signals
- Build validates that consumers can access all fields with current kernel endian types.
- Mount tests on known-good OMFS images should verify superblock/root parsing, inode headers, directory bucket offsets, and extent offsets.
- Cross-architecture or compiler-layout testing is valuable because these structures model persistent disk format.
