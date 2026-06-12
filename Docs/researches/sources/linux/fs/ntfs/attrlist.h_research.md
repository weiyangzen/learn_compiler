# Research: sources/linux/fs/ntfs/attrlist.h

## Purpose
`attrlist.h` exposes the small public interface for NTFS `$ATTRIBUTE_LIST` management.

## Important APIs/data structures
- Declares `ntfs_attrlist_need`, `ntfs_attrlist_entry_add`, `ntfs_attrlist_entry_rm`, and `ntfs_attrlist_update`.
- Pulls in `attrib.h` for `struct ntfs_attr_search_ctx`, `struct ntfs_inode`, and `struct attr_record` dependencies.

## Control flow
- Callers use `ntfs_attrlist_entry_add` after creating an attribute record, `ntfs_attrlist_entry_rm` after removing one, `ntfs_attrlist_update` after in-memory list changes, and `ntfs_attrlist_need` before deciding whether the list can be removed.

## Dependencies
- Depends directly on the attribute subsystem header and indirectly on NTFS inode, MFT, and on-disk attribute-list definitions.

## Integration points
- Primarily included by `attrib.c` and `attrlist.c`.
- Forms the boundary between generic attribute-record mutation and persistence of the special `$ATTRIBUTE_LIST` stream.

## Risks
- The header does not encode locking expectations; callers must know when base inode/extent state and MFT records are stable.
- The remove API depends on a correctly positioned search context with a valid `al_entry`.

## Test/build signals
- Build coverage should verify the declarations match `attrlist.c`.
- Integration tests should indirectly exercise all declarations through attribute add, move, update, and remove operations on files with enough attributes/extents to require an attribute list.
