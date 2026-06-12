# Research: sources/linux/fs/nilfs2/alloc.h

## Purpose
`alloc.h` declares NILFS2 persistent allocator data structures and APIs. It describes how metadata files allocate fixed-size persistent entries, exposes prepare/commit/abort allocation and free operations, defines bitmap helper aliases, and declares the small buffer-head cache used by `alloc.c`.

## Important APIs/Data Structures
- `nilfs_palloc_entries_per_group` computes entries per group from inode block size and bitmap capacity.
- `struct nilfs_palloc_req` carries the requested or allocated entry number plus descriptor, bitmap, and entry buffer heads.
- Public APIs cover block-group initialization, entry block lookup, entry offset calculation, capacity counting, entry allocation/freeing, vector free, and cache setup/clear/destroy.
- Bitmap helper aliases map NILFS allocator bit operations to ext2 atomic bit helpers and little-endian bit scanning helpers.
- `struct nilfs_bh_assoc` stores a block offset and its cached buffer head.
- `struct nilfs_palloc_cache` holds previous descriptor, bitmap, and entry buffers protected by a spinlock.

## Control Flow
Callers initialize allocator geometry with `nilfs_palloc_init_blockgroup`, attach a cache with `nilfs_palloc_setup_cache`, and then use request objects for transactional allocation or free. Allocation callers prepare, either commit or abort, and may then fetch entry blocks to initialize entry contents. Free callers prepare, commit or abort, or use `nilfs_palloc_freev` for batch release.

## Dependencies
The header includes Linux types, buffer heads, and filesystem inode types. It depends on `struct nilfs_palloc_group_desc` and metadata-file state through implementation-side includes, and it relies on ext2 bitmap helpers being available through kernel headers.

## Integration Points
- `alloc.c` implements every declared function.
- `bmap.h` embeds `struct nilfs_palloc_req` inside `union nilfs_bmap_ptr_req` for DAT-backed pointer allocation.
- DAT, ifile, and other NILFS metadata-file users consume these APIs for persistent entry lifecycle management.
- Metadata file state stores the attached `nilfs_palloc_cache`.

## Risks
- Request structs hold buffer-head references; callers must follow prepare with exactly one commit or abort.
- `nilfs_palloc_entries_per_group` assumes one bitmap block per group and little-endian bitmap layout.
- Cache pointers are shared under a spinlock; clearing or destroying the cache while users still hold allocator operations would be unsafe.
- The ext2 bit helper aliases are part of the allocator's concurrency contract and endian behavior.

## Test/Build Signals
- Header build coverage comes from all NILFS2 metadata users and `alloc.c`.
- Runtime validation should include allocator cache hit/miss paths, allocation wrapping behavior, abort paths, and vector free.
- Static analysis should flag unmatched prepare/commit/abort paths and leaked buffer-head references.
