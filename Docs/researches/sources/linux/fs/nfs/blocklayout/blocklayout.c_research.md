# Research: sources/linux/fs/nfs/blocklayout/blocklayout.c

## Purpose
`blocklayout.c` implements the NFSv4.1 pNFS block and SCSI layout driver callbacks. It maps pNFS extents to local block devices, issues bios for read/write page lists, decodes layout segments, verifies extent coverage, handles layout commits/returns, and registers layoutdriver types.

## Important APIs/Data Structures
- Module metadata and aliases for layout types 3 and 5.
- `struct parallel_io` tracks outstanding bios and invokes pNFS completion when the last bio completes.
- Core callbacks: `bl_read_pagelist()`, `bl_write_pagelist()`, layout header/segment alloc/free, `bl_return_range()`, layoutcommit prepare/cleanup, pageio read/write ops, and layoutdriver registration.
- Uses `struct pnfs_block_extent`, `struct pnfs_block_layout`, `struct pnfs_block_dev_map`, `struct nfs_pgio_header`, and `struct pnfs_layoutdriver_type`.

## Control Flow
Read/write pagelist callbacks allocate a `parallel_io`, start a block plug, walk pages and extents, translate file sectors through extent and device maps, build bios with `do_add_page_to_bio()`, submit bios at extent/device boundaries, and finish by dropping the parallel ref. Read holes are zero-filled. Bio completions set `pnfs_error`, mark layout/device unavailable on I/O errors, and schedule cleanup work that calls pNFS read/write done callbacks. Write cleanup marks extents written and participates in layoutcommit. Layout segment allocation decodes XDR extents, gets/validates device IDs, verifies extent ordering/COW rules, and inserts extents into RB trees. Init registers block and SCSI layoutdriver types after initializing rpc_pipefs support; exit unregisters both and cleans up pipefs.

## Dependencies
Depends on Linux bio/block APIs, NFS pNFS core, NFSv4 session/deviceid helpers, rpc task work, extent-tree helpers, device registration/resolution, and the structures in `blocklayout.h`.

## Integration Points
Registered with `pnfs_register_layoutdriver()` for `LAYOUT_BLOCK_VOLUME` and `LAYOUT_SCSI`. NFS pageio uses `bl_pg_read_ops` and `bl_pg_write_ops` to decide alignment, initialize pNFS I/O, and fall back to MDS when needed. Device failures interact with NFS deviceid negative caching and layout return/error marking.

## Risks
Source contains duplicated lines in multiple places, including a duplicated `if (extent_length <= 0)`, a duplicated `const struct nfs4_deviceid *id, const struct cred *cred,` parameter pair in `bl_find_get_deviceid()`, and duplicated `if (pgio->pg_lseg &&` in `bl_pg_init_read()`, all of which are significant build-risk signals if this is the exact source compiled. Sector/byte/page alignment is critical; unaligned DIO falls back to MDS. Bio mapping must respect device map boundaries or I/O can target wrong sectors. Parallel I/O refcounting must invoke completion exactly once.

## Test/Build Signals
Build with `CONFIG_PNFS_BLOCK` is the first gate and should expose the duplicated source issues if present. Runtime validation includes pNFS block read/write over holes and real devices, DIO alignment fallback, layout segment XDR decode failure paths, unavailable device retry behavior, layoutcommit extent marking, and module init/exit registration logs.
