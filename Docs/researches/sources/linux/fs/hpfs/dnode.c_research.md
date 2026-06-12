# Research: sources/linux/fs/hpfs/dnode.c

## Purpose
This file manages HPFS directory dnode trees, including dirent insertion, deletion, splitting, balancing, traversal, and readdir position repair.

## Important APIs and Data Structures
Public helpers include `hpfs_add_pos()`, `hpfs_del_pos()`, `hpfs_add_de()`, `hpfs_add_dirent()`, `hpfs_remove_dirent()`, `hpfs_count_dnodes()`, `hpfs_de_as_down_as_possible()`, `map_pos_dirent()`, `map_dirent()`, `hpfs_remove_dtree()`, and `map_fnode_dirent()`. Core structures are `struct dnode`, `struct hpfs_dirent`, down pointers, root flags, and `i_rddir_off` live position arrays.

## Control Flow
Insertion searches down the ordered dnode tree and adds an entry if space exists. If a dnode overflows, it builds a temporary oversized node, allocates additional dnodes, splits entries, promotes a separator entry upward, and creates a new root when necessary. Deletion removes a dirent, may move an adjacent subtree entry upward, and deletes empty dnodes. Traversal helpers map positions and names through the same ordered tree.

## Dependencies
The file depends on dnode allocation/freeing, dnode mapping, name comparison, fnode mapping for parent lookup, cycle detection, and 4-sector buffer dirtying.

## Integration Points
`dir.c` uses mapping and position helpers for lookup and readdir. `namei.c` uses add/remove helpers for create, unlink, mkdir, rmdir, and rename. `inode.c` uses `map_fnode_dirent()` to write inode metadata back into its parent directory entry.

## Risks
Directory-tree updates are high risk: allocation failure during splitting can corrupt the directory, and the code explicitly preflights free dnodes before mutations. Live readdir offsets must be adjusted whenever entries move. Corrupt down/up pointers can cause cycles, so optional cycle detection is important.

## Test and Build Signals
Runtime signals include creating enough names to split dnodes, deleting entries until dnodes collapse, renaming across directories, readdir during mutation, strict-check detection of bad pointers, and empty-directory removal.
