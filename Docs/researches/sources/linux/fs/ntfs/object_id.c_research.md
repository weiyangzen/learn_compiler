# Research: sources/linux/fs/ntfs/object_id.c

## Purpose
`object_id.c` removes NTFS object ID index entries from `$Extend/$ObjId`. It keeps the object ID index consistent when an inode carrying an `AT_OBJECT_ID` attribute is deleted or otherwise loses the attribute.

## Important APIs/Data Structures
- `open_object_id_index()` locates `$Extend/$ObjId` and opens its `$O` index context.
- `remove_object_id_index()` reads the current object GUID from an object-id attribute inode and removes the matching index entry.
- `ntfs_delete_object_id_index()` is the exported deletion entry point.

Local packed structures model `$ObjId` index records: `object_id_index_key` contains the GUID key, `object_id_index_data` contains file ID and birth/domain GUIDs, and `object_id_index` combines an index entry header, key, and data. `objid_index_name` is the UTF-16 `$O` index name.

## Control Flow
The exported delete function first opens the target inode's unnamed `AT_OBJECT_ID` attribute as an attribute inode. It then opens `$Extend/$ObjId`, locks the index inode's MFT record, reads the GUID from the attribute, looks it up in the index, removes it when present, marks the index entry and index MFT record dirty, releases the index context, unlocks, drops inode references, and returns the removal status.

## Dependencies
The file includes `ntfs.h`, `index.h`, and `object_id.h`. It depends on Unicode conversion, `ntfs_iget()`, `ntfs_lookup_inode_by_name()`, index context management, `ntfs_index_lookup()`, `ntfs_index_rm()`, `ntfs_inode_attr_pread()`, `ntfs_attr_iget()`, and MFT dirty marking.

## Integration Points
`namei.c` calls `ntfs_delete_object_id_index()` when the last FILE_NAME link is removed. The code integrates with `$Extend` system-file lookup and NTFS index mutation. `object_id.h` exposes the index name and delete function to the rest of the driver.

## Risks
If `$ObjId` cannot be opened, the function silently skips index removal after opening the attribute and returns the current `ret` value, which may leave stale index metadata. Incorrect locking of the index inode would risk concurrent index mutation. The code assumes the first bytes of the object-id attribute contain a GUID of exactly `sizeof(struct guid)`.

## Test/Build Signals
Build signals include packed structure and index API compatibility. Runtime signals should cover deleting files with and without object IDs, missing `$ObjId`, missing index entries, short reads from the object-id attribute, and chkdsk-clean removal of object ID metadata.
