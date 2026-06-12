# Research: sources/linux/drivers/mtd/parsers/brcm_u-boot.c

## Purpose
`brcm_u-boot.c` detects Broadcom U-Boot environment blobs stored in MTD flash and exposes up to two environment partitions.

## Important APIs/Data Structures
- `struct brcm_u_boot_header` contains a little-endian magic and length.
- `brcm_u_boot_parse()` is the MTD parser callback.
- `names[]` provides fixed names: `u-boot-env` and `u-boot-env-backup`.
- `BRCM_U_BOOT_MAGIC`, `BRCM_U_BOOT_STEP`, and `BRCM_U_BOOT_MAX_OFFSET` control signature scanning.

## Control Flow
The parser allocates two partition slots, then scans from offset zero up to the smaller of flash size and 2 MiB in 4 KiB steps. At each step it reads the header, ignores non-bitflip read errors after logging them, and compares the magic. Matching entries become partitions whose size is the header plus the encoded data length. Scanning stops after two hits.

## Dependencies
The file depends on the MTD read API, MTD partition parser registration, OF matching, and little-endian conversion helpers.

## Integration Points
It registers parser `brcm_u-boot` for device tree compatible `brcm,u-boot`. The produced partitions can be consumed by U-Boot environment tooling or higher-level MTD users that look for standard environment names.

## Risks
The parser trusts the on-flash length after magic validation and does not check that the computed partition stays within the device. It scans only the first 2 MiB and only at 4 KiB alignment, so nonstandard placements are missed. If no matches are found it still returns an allocated zero-count table through `*pparts`, relying on caller behavior for cleanup.

## Test/Build Signals
Build coverage is straightforward through MTD parser support. Runtime tests should include primary and backup environment blobs, bad magic, bitflip-tolerant reads, and malformed length values near the end of the scanned window.
