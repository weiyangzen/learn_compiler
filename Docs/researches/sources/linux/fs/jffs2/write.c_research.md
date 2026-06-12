# Research: sources/linux/fs/jffs2/write.c

## Purpose
`write.c` creates and writes JFFS2 raw inode and dirent nodes. It supports new inode setup, file data writes with compression, file creation, unlink/deletion, and hard-link/dirent updates while maintaining in-core inode fragment and dirent lists.

## Important APIs And Data Structures
- `jffs2_do_new_inode()` allocates and initializes an inode cache plus a raw inode header.
- `jffs2_write_dnode()` writes a raw inode/data node and returns a `struct jffs2_full_dnode`.
- `jffs2_write_dirent()` writes a raw dirent node and returns a `struct jffs2_full_dirent`.
- `jffs2_write_inode_range()` writes user data as one or more compressed inode nodes.
- `jffs2_do_create()`, `jffs2_do_unlink()`, and `jffs2_do_link()` implement higher-level namespace changes.
- Uses `struct jffs2_raw_inode`, `struct jffs2_raw_dirent`, inode caches, full dnodes, full dirents, and `struct kvec`.

## Control Flow
New inode setup allocates an inode cache, assigns it to the in-core inode, adds it to the cache table, fills raw inode magic/type/length/header CRC/mode, and initializes version one.

`jffs2_write_dnode()` and `jffs2_write_dirent()` build `kvec` arrays, write to `write_ofs(c)` through `jffs2_flash_writev()`, and on partial failure mark written space obsolete, reserve replacement space once, update stale versions after retry, and retry. Success links a physical raw ref, fills the full node/dirent wrapper, and returns it.

`jffs2_write_inode_range()` loops over the requested logical range. Each iteration reserves at least a minimal node, compresses a page-bounded chunk, fills raw inode fields and CRCs, writes the dnode without internal retry, adds it to the inode fragment tree, obsoletes old metadata, completes the reservation, and advances the caller-visible written length.

`jffs2_do_create()` writes an initial metadata inode node, initializes security and ACL state, then writes the parent directory entry. `jffs2_do_unlink()` either writes a deletion dirent on media that cannot mark obsolete or directly marks the old dirent raw node obsolete when possible, then updates link counts and deletes child dirents for directories. `jffs2_do_link()` writes a new dirent and inserts it in the parent list.

## Dependencies
- Uses reservation and obsolescence APIs from `nodemgmt.c`.
- Uses compression helpers from `compr.h`, CRC32, flash write abstraction, inode-cache helpers, fragment helpers, dirent-list helpers, security init, and ACL init.
- Uses OS inode access macros from `os-linux.h` through `nodelist.h`.

## Integration Points
- Called by VFS create/write/unlink/link paths outside this file.
- Produces raw nodes later parsed by `scan.c`, summarized by `summary.c`, and read by `readinode.c`/`read.c`.
- Security labels are initialized through `security.c` after the initial create node.
- Write buffering and direct flash behavior are selected below `jffs2_flash_writev()`.

## Risks
- Create can leave an initial inode node on flash if later security, ACL, or dirent creation fails; cleanup relies on upper layers and later unlink behavior.
- Retry paths temporarily release inode locks and complete reservations, so version numbers are rechecked and updated after retry.
- Partial writes are marked obsolete using the intended padded length, not the returned length, to prevent later writes inside a possibly corrupt node body.
- Deletion behavior differs sharply depending on `jffs2_can_mark_obsolete()`.
- Directory deletion assumes only deletion dirents remain in the dead directory.

## Test And Build Signals
- Tests should cover compressed and uncompressed data writes, short/failed flash writes with retry, create failures after inode write, deletion on obsolete-markable and non-markable media, hard links, directory unlink cleanup, and metadata obsolescence after first data write.
- Build coverage should include compressor options, security/xattr, ACL, summary, and write-buffer configurations.
- Runtime signals include warnings for invalid dirent names, short writes, failed retry reservation, zero-byte data writes, and fragment insertion failures.
