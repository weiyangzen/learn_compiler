# Research: sources/linux/block/partitions/ldm.c

## Purpose
Implements support for Windows Logical Disk Manager dynamic disks. It validates the LDM metadata region, parses the private database (PRIVHEAD, TOCBLOCK, VMDB, VBLKs), reconstructs fragmented records, and creates Linux partitions for the data extents that belong to the current disk.

## Important APIs/Data Structures
- `ldm_partition(struct parsed_partitions *state)`: top-level dynamic-disk probe.
- Metadata validators: `ldm_validate_partition_table()`, `ldm_validate_privheads()`, `ldm_validate_tocblocks()`, `ldm_validate_vmdb()`.
- VBLK parsing helpers: `ldm_parse_vblk()` plus type-specific decoders such as `ldm_parse_prt3()`, `ldm_parse_vol5()`, `ldm_parse_dsk3()/dsk4()`, `ldm_parse_cmp3()`.
- Fragment handling: `ldm_frag_add()`, `ldm_frag_commit()`, `ldm_frag_free()`.
- Database cache: `struct ldmdb`, `struct vblk`, `struct frag` from `ldm.h`.
- Partition emission: `ldm_create_data_partitions()`.

## Control Flow
`ldm_partition()` starts with a weak MS-DOS partition-table heuristic: the disk must contain at least one partition of type `0x42`. It then allocates an `ldmdb`, validates the three PRIVHEAD copies, derives the database base from `config_start`, validates any present TOCBLOCK copies, and checks VMDB consistency and bounds. After list initialization, `ldm_get_vblks()` scans the VBLK region sector by sector, immediately inserting unfragmented records and caching fragmented groups until all pieces arrive. `ldm_parse_vblk()` reads the common header and dispatches to a per-type parser that uses `ldm_relative()`, `ldm_get_vnum()`, and `ldm_get_vstr()` to decode the variable-width format safely. Once parsing succeeds, `ldm_create_data_partitions()` finds the disk object that matches the current PRIVHEAD GUID and walks sorted partition VBLKs to create the visible data partitions relative to `logical_disk_start`.

## Dependencies
- Generic partition helpers from `check.h`.
- `ldm.h` for on-disk constants and in-memory schema.
- UUID parsing/import helpers, unaligned big-endian readers, list manipulation, slab allocation.
- `linux/msdos_partition.h` for the initial type-`0x42` heuristic.

## Integration Points
- Hooks into the standard partition probe order as another scanner that can claim a disk.
- Uses `state->pp_buf` to annotate output with `[LDM]`.
- Relies on the common block layer for raw sector reads and partition publication.
- Consumes the same disk that the MSDOS parser would see, but only after detecting dynamic-disk markers.

## Risks
- The parser is strict about metadata consistency, version numbers, and size calculations; partially corrupted dynamic disks fail closed.
- The initial type-`0x42` check is intentionally weak and may miss unusual dynamic-disk setups if the protective MBR is absent or rewritten.
- Fragment assembly aborts the whole parse on duplicates or incomplete groups, so single-record damage prevents all downstream partition discovery.
- Unsupported VBLK types are ignored by dispatch, which is safe but can hide newer metadata semantics.

## Test/Build Signals
- Build signal is mostly type/endianness correctness; the file depends on standard kernel primitives and `ldm.h`.
- Runtime success requires realistic LDM images with matching PRIVHEAD/TOCBLOCK/VMDB copies and VBLK tables.
- Good regression coverage would include valid Win2k/XP and Vista metadata, fragmented VBLKs, out-of-range databases, and mismatched backup headers.
