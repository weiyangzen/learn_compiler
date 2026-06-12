# Research: sources/linux/fs/nilfs2/export.h

## Purpose
`export.h` declares NILFS exportfs support for stable file handles, used by NFS/export operations.

## Important APIs/data structures
- `extern const struct export_operations nilfs_export_ops` is the exported operation table.
- `struct nilfs_fid` is a packed NILFS file identifier containing checkpoint number, inode number, generation, parent generation, and parent inode number.

## Control flow
The header only defines the ABI-visible file-handle shape and operation table declaration. Implementation elsewhere encodes and decodes handles using the fields here.

## Dependencies
It includes `<linux/exportfs.h>` and uses fixed-width kernel integer types. Packing is important because file handles are serialized externally.

## Integration points
Superblock setup can install `nilfs_export_ops`. Inode generation values managed in `inode.c` feed the `gen` and `parent_gen` fields. Checkpoint numbers distinguish current and snapshot roots.

## Risks
Changing field order, size, or packing would break file-handle compatibility. Callers must ensure checkpoint and inode identity remain stable enough for exportfs lookups.

## Test/build signals
Build coverage should verify the declaration matches the export implementation. Runtime coverage should include NFS export, file-handle encode/decode, renamed parent handling, and snapshot checkpoint lookup.
