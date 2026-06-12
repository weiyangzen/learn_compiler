# Research: sources/linux/fs/nilfs2/direct.c

## Purpose
`direct.c` implements the small-file direct block pointer backend for NILFS bmaps. It stores block pointers inline in the bmap area until the file must convert to B-tree mapping.

## Important APIs/data structures
- Inline helpers access the direct pointer array after `struct nilfs_direct_node`.
- `nilfs_direct_ops` implements `struct nilfs_bmap_operations`.
- `nilfs_direct_init()` installs direct bmap operations.
- `nilfs_direct_delete_and_convert()` deletes a key and rebuilds direct state from supplied key/pointer arrays during B-tree-to-direct conversion.
- Internal lookup, insert, delete, seek, last-key, gather-data, propagate, and assign helpers implement the bmap contract.

## Control flow
Lookup validates key range and level 1, then returns the inline pointer. Contiguous lookup translates virtual pointers through DAT when needed and counts sequential physical blocks. Insert prepares an allocated pointer, marks the incoming buffer volatile, commits allocation, stores the pointer, marks the bmap dirty, updates target hints, and increments block counters. Delete prepares pointer end, commits, clears the inline pointer, and decrements counters. Propagation either updates DAT for non-volatile buffers or marks existing DAT entries dirty. Assignment writes final physical mappings for physical-pointer mode or starts DAT entries for virtual-pointer mode.

## Dependencies
The module depends on `bmap` and allocator helpers, DAT operations for virtual block numbers, NILFS page/buffer flags, and inode block counter functions.

## Integration points
The generic bmap layer uses `nilfs_direct_ops` for small mappings. When direct mapping cannot insert, B-tree conversion is handled via `btree.c`; when B-tree can shrink, data can be gathered and converted back through `nilfs_direct_delete_and_convert()`.

## Risks
Direct mapping has a hard key limit from `NILFS_DIRECT_KEY_MAX`. Virtual-pointer operations must keep DAT and inline pointer state synchronized. Insert assumes the provided `ptr` is encoded as a `struct buffer_head *`, matching bmap caller conventions.

## Test/build signals
Runtime coverage should include small file read/write/truncate, holes, transition to B-tree, transition back to direct mapping, contiguous lookup with DAT translation, and delayed assignment during segment construction.
