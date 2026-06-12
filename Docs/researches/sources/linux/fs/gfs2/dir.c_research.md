# Research: sources/linux/fs/gfs2/dir.c

## Purpose
Implements GFS2 directory storage and operations, including stuffed directories, extensible hash directories, directory entry scanning, lookup, readdir cookies, insertion, deletion, rename target updates, leaf splitting/doubling, and exhash leaf deallocation.

## Important APIs and Data Structures
- `gfs2_dir_search()`, `gfs2_dir_check()`, `gfs2_dir_add()`, `gfs2_dir_del()`, `gfs2_dir_read()`, `gfs2_dir_mvino()`, `gfs2_dir_exhash_dealloc()`, `gfs2_diradd_alloc_required()`, `gfs2_dir_get_new_buffer()`, and `gfs2_dir_hash_inval()` are the exported directory APIs.
- `struct gfs2_diradd` caches allocation/search results for later insertion.
- `gfs2_qdot` and `gfs2_qdotdot` are global qstrs for dot entries.
- Internal leaf, hash-table, dirent scan, and sort helpers operate on `struct gfs2_dirent` and `struct gfs2_leaf`.

## Control Flow
Small directories can be stuffed inside the dinode. Directory read/write helpers copy to or from the dinode for stuffed directories and otherwise use metadata blocks with GFS2 journaled-data metadata headers. When directories become too large, `dir_make_exhash()` converts them to extensible-hash form with a hash table and leaf blocks. `gfs2_dir_get_hash_table()` reads and caches the hash table, and `gfs2_dir_hash_inval()` drops it when invalidated.

Lookup and insertion use `gfs2_dirent_search()`, which selects stuffed or exhash scanning, validates dirent record sizes/types, follows leaf chains, and returns matching entries or free space. `gfs2_dir_add()` uses precomputed free space if supplied, otherwise searches, converts to exhash, splits leaves, doubles the hash table, or appends a chained leaf until space exists. It then initializes the dirent, writes inode number/type/read-ahead metadata, updates entry counts and timestamps, and adjusts parent link count for child directories.

`gfs2_dir_read()` gathers dirents, assigns stable cookies, optionally sorts entries, and emits them through `dir_context`. Exhash readdir walks hash indexes by leaf depth and does metadata read-ahead. Delete finds either the matching dirent or its predecessor, merges record lengths or marks the first entry as a sentinel, updates leaf and inode counts, timestamps, and link count. Exhash deallocation walks hash table ranges, frees leaf chains with resource-group and quota accounting, zeroes hash pointers, and changes final on-disk mode to regular file to avoid double-free after crashes.

## Dependencies
Depends on GFS2 metadata I/O, glocks, block allocation/mapping from `bmap.c`, quota, resource groups, transactions, buffer-heads, sorting, vmalloc fallback, bio read-ahead, log2 helpers, and CRC32 hashing.

## Integration Points
Directory APIs are used by inode lookup/create/link/unlink/rename paths, dentry revalidation, exportfs parent/name resolution, and truncate/deallocation paths. The file integrates tightly with `bmap.c` for directory block allocation and unstuffing and with transaction/resource-group code for metadata updates.

## Risks
Directory entry parsing must reject malformed record lengths, wrong block types, zero inode sentinels in invalid positions, and corrupt entry counts. Extensible hashing is sensitive to hash-depth math, leaf chain updates, and stable cookie generation. Conversion, split, double, and chained-leaf fallback paths must preserve crash consistency and link counts. Hash cache invalidation requires exclusive glock or glock invalidation context.

## Test and Build Signals
Runtime signals include correct lookup/readdir for stuffed and exhash directories, stable cookies across large directory reads, successful creation in directories requiring split/double/new leaf, correct link counts after adding/removing subdirectories, and consistency warnings on corrupt dirents. Build signals include prototypes in `dir.h`, block mapping helpers, and transaction/resource-group APIs.
