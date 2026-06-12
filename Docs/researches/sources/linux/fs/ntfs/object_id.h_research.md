# Research: sources/linux/fs/ntfs/object_id.h

## Purpose
`object_id.h` declares the small public interface for NTFS object ID index maintenance.

## Important APIs/Data Structures
- `extern __le16 objid_index_name[]` publishes the UTF-16 `$O` index name used by `$Extend/$ObjId`.
- `int ntfs_delete_object_id_index(struct ntfs_inode *ni)` removes the object-id index entry associated with an NTFS inode.

The header references `struct ntfs_inode` through users that have already included NTFS inode definitions.

## Control Flow
There is no runtime control flow in the header. Callers include it when they need to request object ID index cleanup during inode deletion.

## Dependencies
The header has include guards and no direct includes, keeping it lightweight. The implementation in `object_id.c` depends on `ntfs.h` and `index.h`.

## Integration Points
`namei.c` uses this declaration when removing the final link to an inode. The exported index name lets index-opening code consistently address `$ObjId`'s `$O` index.

## Risks
The API is intentionally narrow. Callers must only pass a valid base `struct ntfs_inode`; passing an attribute inode or an inode without a corresponding object ID may return errors from `ntfs_attr_iget()`. Since the header does not include type definitions, include order must provide `struct ntfs_inode`.

## Test/Build Signals
Build signals are unresolved symbol or prototype errors in delete paths. Runtime signals are successful cleanup of `$ObjId` index entries when deleting object-ID-bearing files.
