# Research: sources/linux/fs/gfs2/acl.c

## Purpose
Implements POSIX ACL get and set operations for GFS2 using system extended attributes protected by GFS2 glocks and quota accounting.

## Important APIs and Data Structures
- `gfs2_get_acl()` is the VFS ACL get hook and handles glock acquisition when needed.
- `__gfs2_set_acl()` serializes a POSIX ACL into an xattr and updates the ACL cache.
- `gfs2_set_acl()` is the VFS ACL set hook, including mode adjustment for access ACLs.
- `gfs2_acl_name()` maps `ACL_TYPE_ACCESS` and `ACL_TYPE_DEFAULT` to POSIX ACL xattr names.
- `GFS2_ACL_MAX_ENTRIES()` from `acl.h` bounds ACL size by filesystem block size.

## Control Flow
Get rejects RCU lookup with `-ECHILD`, acquires the inode glock shared if the caller does not already hold it, reads the system xattr with `gfs2_xattr_acl_get()`, converts it with `posix_acl_from_xattr()`, and releases the glock if it was acquired locally.

Set first rejects overlarge ACLs and acquires quota accounting. It takes the inode glock exclusive if necessary, updates inode mode through `posix_acl_update_mode()` for access ACLs, writes or removes the ACL xattr through `__gfs2_xattr_set()`, updates ctime/mode when mode changed, marks the inode dirty, releases locks, and drops quota accounting.

## Dependencies
Depends on POSIX ACL and xattr helpers, GFS2 xattr implementation, glock locking, quota accounting, transactions through xattr setting, and inode dirtying.

## Integration Points
The functions declared in `acl.h` are consumed by GFS2 inode operations. ACL data is stored in GFS2 system extended attributes, tying this file to `xattr.c` and the GFS2 transaction/resource-group machinery used by xattr updates.

## Risks
ACL operations cannot run in RCU mode. Failing to hold the correct glock state risks stale ACL data or cluster-incoherent updates. Mode changes must stay atomic with ACL changes from the VFS perspective. The max entry macro scales with block size and protects xattr storage limits.

## Test and Build Signals
Runtime signals include correct `getfacl`/`setfacl` behavior, `-E2BIG` for oversized ACLs, mode bit changes after setting access ACLs, and stable behavior when caller already holds a glock. Build signals include POSIX ACL APIs and GFS2 xattr prototypes.
