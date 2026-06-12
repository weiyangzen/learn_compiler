# Research: sources/linux/drivers/mtd/spi-nor/intel.c

## Purpose

`intel.c` provides static SPI NOR metadata for a small set of Intel S33B parts. It is table-only and lets the common core recognize these JEDEC IDs and configure locking and volatile software protection.

## Important APIs/Data Structures

- `intel_nor_parts[]` lists `160s33b`, `320s33b`, and `640s33b`.
- Each entry has a 3-byte JEDEC ID, fixed size from 2 MiB to 8 MiB, and flags `SPI_NOR_HAS_LOCK | SPI_NOR_SWP_IS_VOLATILE`.
- `spi_nor_intel` exports the manufacturer descriptor.

## Control Flow

There is no local execution logic. Matching happens in `core.c`; the selected `flash_info` feeds default parameter initialization, and late flag initialization turns the table flags into runtime locking and volatile-protection behavior. The core can then install MTD lock operations and optionally unlock volatile-protected devices during init based on kernel configuration.

## Dependencies

The file depends on public SPI NOR definitions and `core.h`. Runtime behavior depends on the common core and locking implementation, not on local fixups.

## Integration Points

- Participates in JEDEC/name matching through `spi_nor_intel`.
- Locking support integrates with the status-register locking ops.
- Volatile software-protection flag integrates with `spi_nor_init()` unlock policy.

## Risks

- No no-SFDP flags are provided, so these fixed-size entries rely on conservative default read/program/erase behavior unless SFDP is consulted through the deprecated path.
- Incorrect volatile-protection marking can cause unwanted unlocks or leave expected write protection in place.
- Incorrect lock flagging can expose MTD lock/unlock on incompatible status-register layouts.

## Test/Build Signals

- Build should resolve `spi_nor_intel` in the core manufacturer list.
- Probe should show the correct MTD sizes and runtime flags for lock and volatile software protection.
- MTD lock/unlock plus read/write/erase tests should verify status-register behavior on all three densities.
