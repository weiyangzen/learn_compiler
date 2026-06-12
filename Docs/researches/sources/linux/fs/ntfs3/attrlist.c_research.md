# Research: sources/linux/fs/ntfs3/attrlist.c

## Purpose
This file manages ntfs3 attribute lists, which describe attributes split across multiple MFT records. It loads, enumerates, searches, inserts, removes, updates, and destroys the in-memory copy of an inode's `$ATTRIBUTE_LIST`.

## Important APIs/Data Structures
Important APIs are `al_destroy`, `ntfs_load_attr_list`, `al_enumerate`, `al_find_le`, `al_find_ex`, `al_add_le`, `al_remove_le`, and `al_update`. The central data is `ni->attr_list`, containing the list buffer, byte size, dirty flag, and nonresident run tree.

## Control Flow
`ntfs_load_attr_list` handles resident lists by copying resident data and nonresident lists by unpacking runs and reading the list through those runs. `al_enumerate` walks variable-sized entries with boundary validation. Search functions rely on the list's sorted order by type, name, and VCN. `al_add_le` computes insertion size, reallocates or shifts the list buffer, fills a new entry, grows the on-disk `$ATTRIBUTE_LIST` via `attr_set_size_ex`, and writes through immediately if nonresident. `al_remove_le` shifts bytes left and marks the list dirty. `al_update` shrinks or writes the on-disk attribute as needed.

## Dependencies
The file depends on `debug.h`, `ntfs.h`, and `ntfs_fs.h`. It calls run unpack/read/write helpers, name comparison, `attr_set_size_ex`, and resident attribute accessors.

## Integration Points
Attribute insertion, deletion, run repacking, and segmented data attributes use this file to keep list entries synchronized with MFT records. `attrib.c` relies on `al_remove_le`, `al_add_le`, and `al_update` while splitting or collapsing nonresident attributes.

## Risks
Corrupt or malformed list entry sizes can cause traversal errors, so boundary checks are essential. `al_add_le` modifies memory before resizing the on-disk attribute and must undo the shift if `attr_set_size_ex` fails. Sorted-order assumptions are shared with lookup paths; incorrect insertion order can make later attribute searches fail.

## Test/Build Signals
Tests should cover resident and nonresident attribute-list loading, entry enumeration at boundaries, insertion at beginning/middle/end, removal of invalid and valid entries, dirty update to resident and nonresident storage, and failure injection around allocation and `attr_set_size_ex`.
