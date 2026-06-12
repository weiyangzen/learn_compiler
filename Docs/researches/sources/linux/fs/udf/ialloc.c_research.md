# Research: sources/linux/fs/udf/ialloc.c

## Purpose
`ialloc.c` implements inode allocation and freeing for UDF. It allocates the block that stores a new file entry or extended file entry, initializes the VFS inode and UDF inode-private state, assigns ownership and allocation descriptor style, and marks the inode dirty for later writeout.

## Important APIs/Data Structures
- Public APIs: `udf_new_inode` and `udf_free_inode`.
- State used: `struct udf_sb_info`, `struct udf_inode_info`, `struct kernel_lb_addr`, VFS `struct inode`, UDF mount flags for extended file entries, AD-in-ICB, short AD, uid, and gid.
- Allocation helpers: `udf_new_block` and `udf_free_blocks`.
- Identity helpers: `lvid_get_unique_id`, `udf_get_lb_pblock`, `inode_init_owner`, and `insert_inode_locked`.

## Control Flow
`udf_new_inode` allocates a VFS inode, allocates `i_data` sized for either `struct extendedFileEntry` or `struct fileEntry`, obtains a physical file-entry block near the parent directory location, assigns a unique ID and generation, initializes owner/mode with optional mount-forced uid/gid, records the new logical block address, initializes UDF-private counters and permissions, chooses allocation type based on mount flags, initializes timestamps, inserts the inode into the inode cache, marks it dirty, and returns it. Errors mark the inode bad, drop the reference, and return an error pointer.

`udf_free_inode` frees the single block at the inode's recorded file-entry location.

## Dependencies
The file depends on `udfdecl.h`, `udf_i.h`, `udf_sb.h`, VFS inode allocation, scheduler/slab headers, block allocator APIs, logical volume integrity unique IDs, and permission conversion helpers from inode code.

## Integration Points
- Directory creation/namei code outside this subset calls `udf_new_inode` to create files, directories, symlinks, and special nodes.
- `inode.c` writes the dirty initialized inode to disk through `udf_write_inode`/`udf_update_inode`.
- `balloc.c` supplies the block allocation/freeing primitives.
- Mount options from superblock state determine EFE use, allocation descriptor style, and forced ownership.

## Risks
- If block allocation succeeds but later initialization fails, the current error paths mark/drop the inode but do not visibly free the allocated file-entry block in this function; cleanup relies on inode lifecycle behavior.
- `insert_inode_locked` failure after allocation also returns an error; correctness depends on bad-inode teardown not leaking the file-entry block.
- Allocation type choice must match later write/read code expectations, especially AD-in-ICB versus short/long descriptors.
- `i_data` size must match file-entry format exactly or later descriptor writes can overrun or omit data.

## Test/Build Signals
- Tests should cover new inode creation under FE and EFE modes, AD-in-ICB/short/long descriptor modes, forced uid/gid options, ENOSPC from block allocation, and inode-cache insertion failure handling where injectable.
- Build signals require `balloc.o` and `inode.o` helper symbols to link with `ialloc.o`.
