# Research: sources/linux/block/partitions/amiga.c

## Purpose
This file parses Amiga Rigid Disk Block (RDB) partition tables. It scans for an RDB header, validates partition blocks, computes their extents in 512-byte sectors, and publishes Amiga partitions to the generic block partition framework.

## Important APIs/Data Structures
- Uses Amiga on-disk structs `RigidDiskBlock` and `PartitionBlock` from `<linux/affs_hardblocks.h>`.
- `checksum_block()` validates RDB and partition block checksums over big-endian 32-bit words.
- `amiga_partition()` is the sole exported probe used by `core.c`.

## Control Flow
- The parser scans up to `RDB_ALLOCATION_LIMIT` sectors looking for a `RigidDiskBlock` magic value and a valid checksum, with a fallback checksum retry that masks one commonly trashed word.
- Once it finds a valid RDB, it normalizes the Amiga block size into 512-byte units and follows the linked `rdb_PartitionList`.
- Each partition block is re-read in normalized sector units, checksum-validated, and interpreted through the `pb_Environment[]` geometry fields.
- It computes cylinders, heads, sectors, start sector, and extent length with overflow checks before calling `put_partition()`.
- It also appends DOS type and a few environment values to the printed partition summary.

## Dependencies
- Relies on `check.h` for sector access and partition publication.
- Depends on endian helpers and overflow helpers from the generic kernel infrastructure plus AFFS hardblock definitions.

## Integration Points
- Enabled through `CONFIG_AMIGA_PARTITION` and probed from `core.c`.
- Produces standard Linux block partitions that filesystems or tools can later mount or inspect, despite the source metadata being Amiga-specific.

## Risks
- Amiga RDB geometry is expressive enough to overflow naive arithmetic, so the explicit overflow guards are central to correctness.
- The linked-list walk depends on valid `pb_Next` chains; corrupted media can truncate discovery or produce warnings.
- The checksum workaround for a trashed word is compatibility-oriented and increases parser complexity.

## Test/Build Signals
- Important tests are valid RDB images with multiple partitions, damaged checksum cases, non-512 logical block sizes, and extent calculations near 32-bit and large-disk limits.
- Build success depends on AFFS hardblock definitions matching the expectations in this parser.
