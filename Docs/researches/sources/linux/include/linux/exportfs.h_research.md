# Research: sources/linux/include/linux/exportfs.h

## Purpose
Defines the filesystem export operations used by NFSd and file-handle syscalls to encode, decode, validate, and open persistent file handles.

## Important APIs/Data Structures
`MAX_HANDLE_SZ`, `enum fid_type`, `struct fid`, `handle_to_path_flags`, `handle_to_path_ctx`, and file-handle flags describe handle formats and policies. `struct export_operations` contains callbacks for `encode_fh`, `fh_to_dentry`, `fh_to_parent`, `get_name`, `get_parent`, metadata commit, UUID, block mapping/commit, permission, and open. Helpers include export capability predicates, `exportfs_encode_inode_fh()`, `exportfs_encode_fh()`, `exportfs_encode_fid()`, decode functions, and generic inode-number helpers.

## Control Flow
Filesystem code encodes dentries/inodes into handle fragments. NFSd or `open_by_handle_at()` decodes handles through filesystem callbacks, optionally checks subtree/connectability and permissions, and opens or resolves dentries. Generic helpers handle common inode/generation formats.

## Dependencies
Includes types and path headers, and forward-declares VFS structures.

## Integration Points
Integrates VFS, NFS export, open-by-handle syscalls, filesystem-specific persistent IDs, iomap layout operations, and metadata writeback.

## Risks
Handle formats are externally visible and must remain stable. Filesystems with custom `open` or `permission` are not NFS-exportable because nfsd ignores those callbacks. Subtree/connectable handles require parent decoding support.

## Test/Build Signals
Signals include NFS export tests, `name_to_handle_at()`/`open_by_handle_at()` tests, stale handle behavior, generic fh helper tests, and filesystem-specific decode failures.
