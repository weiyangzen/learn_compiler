# Research: sources/linux/drivers/mtd/spi-nor/everspin.c

## Purpose

`everspin.c` adapts the SPI NOR framework for Everspin MRAM/FRAM-like devices that use NOR-style SPI commands but do not require erase operations. It registers non-JEDEC legacy-name entries and a manufacturer default fixup that disables fast-read capability.

## Important APIs/Data Structures

- `everspin_nor_parts[]` lists `mr25h128`, `mr25h256`, `mr25h10`, and `mr25h40`.
- Each part has a fixed size, a sector size equal to full device size, and `SPI_NOR_NO_ERASE`.
- The smaller two parts specify `addr_nbytes = 2`, matching their address-width needs.
- `everspin_nor_default_init()` clears `SNOR_HWCAPS_READ_FAST` because these devices do not support the fast-read opcode.
- `everspin_nor_fixups` wires the default-init hook, and `spi_nor_everspin` exports the manufacturer.

## Control Flow

The core matches these parts by legacy name rather than JEDEC ID. During parameter initialization, defaults initially enable normal read/program support, then `everspin_nor_default_init()` removes fast read. Later `spi_nor_set_mtd_info()` sees `SPI_NOR_NO_ERASE` and sets `MTD_NO_ERASE` instead of installing `_erase`.

## Dependencies

The file depends on MTD SPI NOR public definitions and `core.h`. It relies on `core.c` legacy device IDs that include the Everspin names and on the common MTD setup to interpret `SPI_NOR_NO_ERASE`.

## Integration Points

- Works with legacy modalias entries in `core.c` for non-JEDEC MRAM devices.
- The default-init fixup participates in the normal `spi_nor_init_params()` layering before SFDP/no-SFDP selection.
- MTD receives a no-erase device, changing how upper layers should treat writes compared with flash.

## Risks

- Treating MRAM as NOR while disabling erase is unusual; upper-layer assumptions about erase-before-write must respect `MTD_NO_ERASE`.
- Incorrect address width on small parts would corrupt addressing because detection is name-based and no JEDEC/SFDP correction is available.
- Accidentally re-enabling fast read through future generic defaults would break devices unless the fixup remains effective.

## Test/Build Signals

- Build validates the manufacturer export and fixup signature.
- Probe by legacy names should produce MTD devices with `MTD_NO_ERASE`, no `_erase` callback, and no fast-read capability in debugfs.
- Write/read tests should confirm direct overwrite semantics expected for these memory devices.
