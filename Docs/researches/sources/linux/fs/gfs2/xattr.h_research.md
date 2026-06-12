# Research: sources/linux/fs/gfs2/xattr.h

## Purpose
`xattr.h` defines GFS2 extended attribute layout helpers and declares the xattr set/deallocation/ACL retrieval APIs used outside `xattr.c`.

## Important APIs/data structures
Macros decode EA record length, data length, total used size, stuffed state, last-record flag, and record-relative name/data/pointer/next locations: `GFS2_EA_REC_LEN`, `GFS2_EA_DATA_LEN`, `GFS2_EA_SIZE`, `GFS2_EA_IS_STUFFED`, `GFS2_EA_IS_LAST`, `GFS2_EAREQ_SIZE_STUFFED`, `GFS2_EA2NAME`, `GFS2_EA2DATA`, `GFS2_EA2DATAPTRS`, `GFS2_EA2NEXT`, and `GFS2_EA_BH2FIRST`. `struct gfs2_ea_request` represents a pending write, and `struct gfs2_ea_location` records a found EA and its previous record.

## Control flow
Callers build a request or location, then pass control to `xattr.c`. The macros are used while iterating an EA block: start at `GFS2_EA_BH2FIRST`, inspect each header, use name/data helpers for payloads, and advance with `GFS2_EA2NEXT` until the last flag is seen.

## Dependencies
The header depends on GFS2 on-disk EA headers and endian conversion macros. Public prototypes depend on `struct inode`, `struct gfs2_inode`, and xattr data buffers.

## Integration points
`__gfs2_xattr_set` is used by VFS xattr handlers and ACL code. `gfs2_ea_dealloc` is called by inode eviction. `gfs2_xattr_acl_get` supports POSIX ACL loading from system xattrs.

## Risks
The pointer macros assume the caller has already validated record boundaries; using them on corrupt metadata can walk outside the buffer. `GFS2_EAREQ_SIZE_STUFFED` computes the direct-storage size and must stay consistent with `ea_calc_size` in `xattr.c`.

## Test/build signals
Build signals are macro/prototype compatibility with `xattr.c`. Runtime signals include correct name/data parsing for stuffed and unstuffed EAs, successful ACL xattr reads, and safe rejection of malformed record lengths.
