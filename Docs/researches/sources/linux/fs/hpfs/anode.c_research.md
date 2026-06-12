# Research: sources/linux/fs/hpfs/anode.c

## Purpose
This file handles HPFS anode B+ trees that map file-relative sectors to disk sectors and also stores indirect extended-attribute data.

## Important APIs and Data Structures
`hpfs_bplus_lookup()` resolves file sectors through fnode/anode B+ tree headers. `hpfs_add_sector_to_btree()` appends sectors and splits nodes as needed. `hpfs_remove_btree()`, `hpfs_truncate_btree()`, and `hpfs_remove_fnode()` free allocation trees. `hpfs_ea_read()`, `hpfs_ea_write()`, and `hpfs_ea_remove()` provide sector-stream access for external EA storage.

## Control Flow
Lookup descends internal B+ tree nodes until it reaches external extents, then returns the disk sector and updates the inode's extent cache. Append first tries to extend the last physical extent in place; if that fails, it allocates a sector and inserts a new external node, creating and linking anodes when current nodes are full. Removal walks trees iteratively to avoid deep recursion. Truncation drops extents beyond the requested sector count.

## Dependencies
The file depends on anode/fnode mapping from `map.c`, sector allocation/freeing from `alloc.c`, buffer-head dirtying, cycle detection via `hpfs_stop_cycles()`, and B+ tree layout helpers from `hpfs.h` and `hpfs_fn.h`.

## Integration Points
`file.c` uses lookup and append for data I/O. `ea.c` uses EA read/write/remove for external attribute storage. `inode.c` and `namei.c` indirectly depend on these helpers when deleting files, truncating files, or storing symlink EAs.

## Risks
B+ tree split and parent-pointer maintenance are fragile; failure after partial allocation can leak or corrupt metadata if rollback misses a node. The code assumes append-only growth for file writes. Cycle checks are optional based on mount check level, so bad media can otherwise produce repeated traversal.

## Test and Build Signals
Runtime signals include reading fragmented files, appending across extent and anode boundaries, truncating files to zero and partial sizes, deleting files with external EAs, and strict-check mode detecting bad tree structure or allocation references.
