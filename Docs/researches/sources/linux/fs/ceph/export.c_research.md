# Research: sources/linux/fs/ceph/export.c

## Purpose
This file implements CephFS export operations used by NFS/exportfs. It encodes Ceph inodes into file handles, reconstructs dentries and parents from those handles, supports special snapped-inode handles, resolves parent directories through the MDS, and provides child names for exportfs reconnect and path construction.

## Important APIs/Data Structures
The main integration object is `ceph_export_ops`, which provides `.encode_fh`, `.fh_to_dentry`, `.fh_to_parent`, `.get_parent`, and `.get_name`. The helper `ceph_lookup_inode()` is externally visible and returns a live nonzero-link inode by number.

File handle formats are `struct ceph_nfs_fh` for an inode number, `struct ceph_nfs_confh` for inode plus parent inode, and `struct ceph_nfs_snapfh` for snapped inode number, snap id, parent inode, and name hash. The handle sizes are expressed in u32 units as `CEPH_FH_BASIC_SIZE`, `CEPH_FH_WITH_PARENT_SIZE`, and `CEPH_FH_SNAPPED_INODE_SIZE`.

Core helpers include `ceph_encode_fh()`, `ceph_encode_snapfh()`, `__lookup_inode()`, `__fh_to_dentry()`, `__snapfh_to_dentry()`, `ceph_fh_to_dentry()`, `__get_parent()`, `ceph_get_parent()`, `ceph_fh_to_parent()`, `__get_snap_name()`, and `ceph_get_name()`.

## Control Flow
Encoding first diverts snapped inodes to `ceph_encode_snapfh()`. Normal handles contain only the inode number unless exportfs supplies a parent inode, in which case the connected handle also stores the parent inode and returns a parent-aware fileid type. Snapped handles derive parent and hash from an alias dentry when possible; snapdir or parentless directory cases encode the inode as its own parent and use hash zero.

Handle-to-dentry reconstruction validates handle type and length, rejects reserved vinos, checks the local inode cache, and otherwise sends `CEPH_MDS_OP_LOOKUPINO` to any MDS with inode and optional xattr caps. Normal dentry conversion calls `ceph_do_getattr()` for link caps before treating unlinked, unopened files as stale. Snapped handle conversion builds a `struct ceph_vino` for either target or parent, passes snapid/parent/hash hints to lookupino when needed, maps snapdir head inodes to snapdir inodes, and returns either an alias or root dentry for unlinked snapshot directories.

Parent lookup uses `CEPH_MDS_OP_LOOKUPPARENT` when possible. `ceph_get_parent()` has special snap handling: non-directory snapped children are unsupported, snapped directories are mapped through their head inode and snapdir, and unlinked snapdirs are returned as roots to stop exportfs from walking farther. `ceph_fh_to_parent()` either decodes a snapped parent or uses lookupparent, falling back to the encoded parent inode when lookupparent reports `-ENOENT`.

Name lookup uses `CEPH_MDS_OP_LOOKUPNAME` for normal inodes and decodes encrypted directory names through `ceph_fname_to_usr()`. Snapshot names are found by scanning `LSSNAP` replies from the snapdir until a matching snapid appears, while the snapdir itself uses the configured `snapdir_name`.

## Dependencies
The file depends on Linux exportfs APIs, dentry alias/root helpers, packed handle layout rules, unaligned-safe raw file handle storage, MDS lookup operations, Ceph vino/snap identifiers, xattr security checks, snapdir helpers, dentry hashing from `dir.c`, and fscrypt name conversion from `crypto.h`. It includes local `super.h`, `mds_client.h`, and `crypto.h`.

## Integration Points
`ceph_export_ops` is installed on the CephFS superblock so NFS/exportfs can reconnect dentries by file handle. It integrates with the MDS client through `LOOKUPINO`, `LOOKUPPARENT`, `LOOKUPNAME`, and `LSSNAP`; with inode cache helpers through `ceph_find_inode()` and `ceph_get_snapdir()`; with dcache through `d_obtain_alias()` and `d_obtain_root()`; and with encrypted directory support through alternate-name decoding.

`ceph_dentry_hash()` from `dir.c` is part of the snapped file handle contract because snapped non-snapdir children may require parent inode plus hash to disambiguate lookup. Link-cap getattr in `__fh_to_dentry()` aligns exportfs stale-handle behavior with open-file tracking from the Ceph inode state.

## Risks
File handle compatibility is fragile because the code reuses generic fileid types while storing Ceph-specific packed payloads. Buffer length negotiation through `max_len` must be correct or exportfs callers receive invalid handles. Snapped inode reconstruction is especially sensitive to parent/hash availability, MDS support for snapped lookup, and unlinked snapshot directory handling.

Local inode-cache hits still need shutdown and link checks to avoid resurrecting stale objects. Name recovery for snapshots can require paginated `LSSNAP` scans and can fail with `-ENOENT` if the snap disappears. Encrypted parent directories require alternate names from the MDS and user-name conversion; missing crypto context or inconsistent MDS replies can prevent exportfs path reconstruction.

## Test/Build Signals
Build signals include `CONFIG_EXPORTFS`-style export operation signatures and successful compilation against Ceph MDS and crypto helpers. Runtime signals include stable NFS file handles for normal files, connected handles resolving parents, stale handles for removed unopened files, successful export of snapdir and snapped directory cases, encrypted name recovery through `get_name`, correct fallback from `LOOKUPPARENT` to encoded parent inode, and no reserved-vino or shutdown-inode handles being accepted.
