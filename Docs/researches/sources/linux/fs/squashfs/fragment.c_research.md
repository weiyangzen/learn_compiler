# Research: sources/linux/fs/squashfs/fragment.c

## Purpose
Handles SquashFS fragment lookup. Fragments are compressed tail-end blocks shared by small file tails for better compression.

## Important APIs/Data Structures
- `squashfs_frag_lookup()` maps a fragment number to disk block and compressed size.
- `squashfs_read_fragment_index_table()` reads the mount-time fragment index table.
- Uses `struct squashfs_fragment_entry` from `squashfs_fs.h`.

## Control Flow
Mount reads the fragment index table and stores it in `msblk->fragment_index`. Later inode and file read paths call `squashfs_frag_lookup()`, which computes metadata block/offset for the fragment entry, reads it through `squashfs_read_metadata()`, returns the start block, and decodes the compressed size.

## Dependencies
Depends on `squashfs_read_table()`, `squashfs_read_metadata()`, and table macros from `squashfs_fs.h`. Uses `msblk->fragments` and `msblk->fragment_index`.

## Integration Points
`super.c` reads the index table when fragments exist and initializes the fragment cache. `inode.c` resolves fragment IDs during regular inode creation. `file.c` uses fragment block/size/offset to read tail pages.

## Risks
A fragment index outside `msblk->fragments` returns `-EIO`. Table sanity only checks bounds and first pointer ordering; corrupted individual entries are caught later through metadata read or block-size validation.

## Test/Build Signals
Images with small files and tail fragments should mount and read correctly. Corrupt fragment tables should fail mount or fragment lookup cleanly.
