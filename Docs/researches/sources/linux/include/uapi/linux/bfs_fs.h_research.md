# Research: sources/linux/include/uapi/linux/bfs_fs.h

## Purpose
`bfs_fs.h` defines the on-disk UAPI layout for the BFS filesystem. It exposes block sizing, magic values, inode and directory entry formats, superblock layout, and helper macros for converting between inode numbers, offsets, file sizes, file blocks, and dirty-state detection.

## Important APIs/data structures
- Constants:
  - `BFS_BSIZE_BITS` and `BFS_BSIZE` define 512-byte filesystem blocks.
  - `BFS_MAGIC` identifies a BFS superblock.
  - `BFS_ROOT_INO` sets the root inode number to 2.
  - `BFS_INODES_PER_BLOCK` declares eight inodes per block.
  - `BFS_VDIR` and `BFS_VREG` define SVR4 vnode type values for directories and regular files.
  - `BFS_NAMELEN`, `BFS_DIRENT_SIZE`, and `BFS_DIRS_PER_BLOCK` define fixed directory entry sizing.
- On-disk structures:
  - `struct bfs_inode` stores inode number, block range, end offset, vnode type, mode, ownership, link count, times, and padding.
  - `struct bfs_dirent` stores a little-endian inode number and a 14-byte filename.
  - `struct bfs_super_block` stores magic, data/inode range markers, free-space markers, filesystem and volume names, and padding.
- Helper macros:
  - `BFS_OFF2INO(offset)` and `BFS_INO2OFF(ino)` convert inode table byte offsets and inode numbers.
  - `BFS_NZFILESIZE(ip)` and `BFS_FILESIZE(ip)` compute file size from inode fields.
  - `BFS_FILEBLOCKS(ip)` computes allocated block count.
  - `BFS_UNCLEAN(bfs_sb, sb)` detects an unclean filesystem when free-space markers are set and the mount is not read-only.

## Control flow
This header provides formulas used by BFS mounting and directory/file operations:
- Mount code reads `struct bfs_super_block`, validates `BFS_MAGIC`, and uses range fields to identify valid inode/data regions.
- Inode lookup converts inode numbers to fixed offsets with `BFS_INO2OFF`, reads `struct bfs_inode`, and interprets little-endian fields.
- Directory iteration reads fixed 16-byte `struct bfs_dirent` entries, using the inode field and 14-byte name.
- File sizing checks whether `i_sblock` is zero before using `i_eoffset`, `i_sblock`, and `i_eblock`.
- Dirty-state checks use `BFS_UNCLEAN` to decide whether the filesystem has pending free-space metadata state that matters for writable mounts.

## Dependencies
- Includes `linux/types.h` for `__le16`, `__le32`, signed and unsigned fixed-width types.
- The helper macros call `le32_to_cpu()` and reference `SB_RDONLY`, so practical users must include the endian conversion and superblock flag definitions before using those macros.
- On-disk fields are explicitly little-endian for major filesystem metadata.

## Integration points
- Integrates with BFS filesystem mount, inode, directory, and file-size handling code.
- Exposes structures to user-space filesystem tools that inspect or repair BFS images.
- The inode offset macros define the stable layout relationship between the superblock, inode table, and root inode.
- `BFS_UNCLEAN` bridges on-disk superblock fields with the in-memory mount's read-only flag.

## Risks
- Fixed 512-byte blocks and fixed directory entries constrain all layout calculations; changing constants would break existing images.
- Directory names are fixed-length byte arrays and may not be NUL-terminated.
- Helper macros evaluate arguments directly and assume valid pointers/offsets; careless use can cause repeated evaluation or invalid arithmetic.
- `BFS_FILESIZE` and `BFS_FILEBLOCKS` depend on `i_sblock == 0` as an empty-file marker.
- The macros depend on external endian and superblock definitions not included by this header, so standalone use of every macro may fail without additional includes.

## Test/build signals
- Compile tests should include the header and separately exercise the macros in a context that includes endian helpers and `SB_RDONLY`.
- Filesystem image tests should validate `sizeof(struct bfs_inode)`, `sizeof(struct bfs_dirent)`, and superblock size/padding expectations.
- Round-trip tests for `BFS_OFF2INO` and `BFS_INO2OFF` should include `BFS_ROOT_INO` and later inode numbers.
- Mount/fsck tests should cover empty files, non-empty files, max-length directory names, clean superblocks, and unclean writable superblocks.
