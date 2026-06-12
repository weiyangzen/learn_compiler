# Research: sources/linux/fs/gfs2/export.c

## Purpose
Implements GFS2 exportfs operations for NFS/file-handle support: encoding inode identifiers, resolving file handles back to dentries, finding parents, and deriving child names.

## Important APIs and Data Structures
- `gfs2_export_ops` installs `.encode_fh`, `.fh_to_dentry`, `.fh_to_parent`, `.get_name`, and `.get_parent`.
- File handle sizes are `GFS2_SMALL_FH_SIZE`, `GFS2_LARGE_FH_SIZE`, and `GFS2_OLD_FH_SIZE`.
- File handles store `i_no_formal_ino` and `i_no_addr` for the object and optionally its parent.
- `struct get_name_filldir` wraps a `dir_context` plus target inode number and output name buffer.

## Control Flow
Encoding writes the inode's formal inode number and block address into big-endian handle words. If a parent is provided and the caller supplied enough space, it appends the parent's identifiers; otherwise it reports the required size with `FILEID_INVALID`.

Handle decoding reconstructs `struct gfs2_inum_host` from handle words and calls `gfs2_lookup_by_inum()` followed by `d_obtain_alias()`. Parent decoding uses the parent half of large/old handles. `gfs2_get_name()` takes the parent directory glock shared, scans directory entries with `gfs2_dir_read()`, and copies the matching child name. `gfs2_get_parent()` looks up `..` through `gfs2_lookupi()`.

## Dependencies
Depends on exportfs, GFS2 directory reading, glocks, inode lookup by inum, superblock/resource-group utilities, and on-disk GFS2 inode numbers.

## Integration Points
The exported operation table is installed by GFS2 superblock setup to support NFS export and other file-handle based VFS operations. It reuses directory APIs from `dir.c` and inode lookup paths from the broader GFS2 codebase.

## Risks
Stale or malformed file handles must not resolve to the wrong inode; zero formal inode numbers return `-ESTALE`. `get_name` requires a directory scan under the parent glock, which can be expensive for large directories. Handle size compatibility includes an old size variant, so decoding must remain conservative.

## Test and Build Signals
Runtime signals include successful NFS export operations, stable file-handle round trips across lookup/drop-cache cycles, `-ESTALE` for invalid handles, and correct parent/name recovery. Build signals include `export_operations` API compatibility and GFS2 lookup/directory prototypes.
