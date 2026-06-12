# Research: sources/linux/block/partitions/acorn.c

## Purpose
This file contains the Acorn-family partition parsers used on older Acorn storage formats. It supports multiple vendor-specific layouts such as Cumana, ADFS, ICS, PowerTec, EESOX, and optional RISCiX/Linux sub-layouts layered on top of those base formats.

## Important APIs/Data Structures
- Shared helper `adfs_partition()` validates an ADFS boot block and extracts a `struct adfs_discrecord`.
- Optional sub-parsers `riscix_partition()` and `linux_partition()` decode nested RISCiX or Linux partition descriptions from non-ADFS regions.
- Public entry points exposed to `core.c` are `adfspart_check_CUMANA()`, `adfspart_check_ADFS()`, `adfspart_check_ICS()`, `adfspart_check_POWERTEC()`, and `adfspart_check_EESOX()`.
- Format-specific structs include `riscix_record`, `linux_part`, `ics_part`, `ptec_part`, and `eesox_part`.

## Control Flow
- Each top-level probe reads one or more fixed sectors with `read_part_sector()`, validates a format-specific checksum or signature, and writes partitions via `put_partition()`.
- Cumana and ADFS flows decode ADFS metadata first, then may recurse into RISCiX or Linux-specific sub-layouts for the non-ADFS tail.
- ICS and PowerTec treat sector 0 as a table and iterate records until size exhaustion or slot limits.
- EESOX decrypts its table with a hard-coded XOR pattern, infers partition sizes from successive start offsets, and uses disk capacity for the final extent.

## Dependencies
- Uses `check.h` for `parsed_partitions`, sector reading, and partition publication.
- Depends on ADFS on-disk definitions from `<linux/adfs_fs.h>` and block-size constants from `<linux/buffer_head.h>`.

## Integration Points
- All top-level functions are conditionally inserted into `core.c`'s `check_part[]`, and probe ordering matters because some Acorn formats can coexist with stale MSDOS-looking data.
- Nested Linux and RISCiX detections extend the basic partition entry set visible to the generic block layer.

## Risks
- The file intentionally handles many nonstandard, partly undocumented formats; several comments note incomplete understanding of vendor conventions.
- Many structures are inferred from raw sectors, so checksum or bound mistakes can create bogus partitions.
- Some paths derive final sizes indirectly from disk capacity or next-partition offsets, which is fragile on corrupted media.

## Test/Build Signals
- Build coverage depends on the individual `CONFIG_ACORN_PARTITION_*` symbols enabled by Kconfig.
- Useful runtime tests are known-good Acorn disk images for each supported vendor format, plus malformed checksum cases and nested RISCiX/Linux tables.
