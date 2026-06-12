# Research: sources/linux/block/partitions/aix.c

## Purpose
This file implements the AIX logical-volume partition scanner. It reads AIX LVM metadata directly from disk and publishes only the simple case where logical volumes are contiguous enough to be represented as Linux partitions.

## Important APIs/Data Structures
- On-disk metadata structs include `lvm_rec`, `vgda`, `lvd`, `lvname`, `ppe`, and `pvd`.
- `read_lba()` is a local helper that reads arbitrary byte counts from 512-byte sectors through `read_part_sector()`.
- `alloc_pvd()` and `alloc_lvn()` allocate and read the physical-volume descriptor and logical-volume name tables.
- `aix_partition()` is the exported probe used by `core.c`.

## Control Flow
- `aix_partition()` starts by reading the AIX LVM header at sector 7, validating version 1, and extracting physical-partition sizing plus the VGDA location.
- It then reads VGDA metadata to determine how many logical volumes exist and loads the logical-volume descriptor table and the name table.
- The parser walks the physical partition entries in the PVD, tracking whether logical partitions appear contiguously and in order.
- When a full logical volume is seen as contiguous, it publishes a block partition with `put_partition()` and prints the logical volume name into the partition scan buffer.
- The implementation ignores noncontiguous logical volumes because Linux block partitions require a simple linear extent.

## Dependencies
- Uses only `check.h` plus generic allocation helpers; all AIX-specific disk layout knowledge is encoded locally.
- Depends on `get_capacity()` and the generic sector-reading contract from the partition core.

## Integration Points
- Registered conditionally in `core.c` through `CONFIG_AIX_PARTITION`.
- Produces partition entries that represent logical volumes, not raw AIX partition-table slots, so it feeds higher layers a simplified view of AIX storage.

## Risks
- The parser intentionally supports only contiguous logical volumes, so partial detection is expected on complex AIX layouts.
- Metadata offsets and counts come from disk without much redundancy; corrupted VGDA or PVD data can suppress partitions or misidentify them.
- The code mixes 32-bit and 64-bit size calculations around physical-partition sizing, so overflow and bounds discipline matter.

## Test/Build Signals
- Best runtime signals are AIX disk images with contiguous and noncontiguous LVs, unsupported-version headers, and truncated metadata.
- Build requirements are modest because the file has few external dependencies beyond the generic partition framework.
