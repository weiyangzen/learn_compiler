# Research: sources/linux/drivers/mtd/parsers/parser_trx.c

## Purpose
`parser_trx.c` parses Broadcom TRX firmware containers into loader, linux, and data partitions.

## Important APIs/Data Structures
- `struct trx_header` models the TRX magic, length, CRC, flags, version, and three component offsets.
- `parser_trx_parse()` is the MTD parser callback.
- `parser_trx_data_part_name()` peeks at the data component magic to name it `ubi` or `rootfs`.
- `TRX_MAGIC` and optional DT property `brcm,trx-magic` define accepted container magic.

## Control Flow
The parser reads an optional alternate TRX magic from device tree, allocates up to four partition entries, and reads the TRX header from offset zero. If the magic does not match, it returns `-ENOENT`. It treats a nonzero third offset as evidence of an LZMA loader, then adds `loader`, `linux`, and data partitions in offset order. Partition sizes are inferred from the next partition offset or the end of the MTD device.

## Dependencies
The file depends on MTD read APIs, OF property reads, partition parser registration, and UBI erase-counter magic for data partition naming.

## Integration Points
It registers parser `trx` for compatible `brcm,trx`. Other parsers, such as `bcm47xxpart.c`, can set partition `types` to `trx` to request nested parsing of an active firmware partition.

## Risks
The parser does not validate TRX length, CRC, or monotonic component offsets. A malformed offset array can yield zero-sized or overlapping partitions. The data partition name depends on a single magic read and defaults to `rootfs` on read errors, which may hide UBI detection failures.

## Test/Build Signals
Tests should include default and DT-provided magic, TRX with and without loader, UBI and squashfs/rootfs data components, read failures, and malformed offset ordering. Build signals include parser registration and OF match table compilation.
