# Research: sources/linux/drivers/mtd/nand/raw/sharpsl.c

## Purpose

`sharpsl.c` is a board-specific raw NAND driver for Sharp SL-C7xx style devices. It maps a small register block, controls NAND CLE/ALE/CE lines through Sharp-specific flash control bits, and uses a simple on-host hardware Hamming ECC generator.

## Important APIs/Data Structures

- `struct sharpsl_nand` embeds a `nand_controller`, a `nand_chip`, and the mapped register base.
- Register offsets such as `ECCLPLB`, `ECCLPUB`, `ECCCP`, `ECCCNTR`, `ECCCLRR`, `FLASHIO`, and `FLASHCTL` describe the board glue logic.
- `sharpsl_nand_hwcontrol()` implements legacy `cmd_ctrl` by translating NAND core control bits into `FLASHCTL` values.
- `sharpsl_attach_chip()` fills `chip->ecc` for 256-byte, 3-byte, 1-bit Hamming ECC when `NAND_ECC_ENGINE_TYPE_ON_HOST` is selected.
- Platform data (`struct sharpsl_nand_platform_data`) supplies the OOB layout, bad-block pattern, partition parsers, and static partitions.

## Control Flow

Probe requires platform data, allocates the private object, maps the memory resource, initializes the embedded NAND controller, sets MTD parent and OOB layout, enables write protect control through `FLWP`, installs legacy IO callbacks, and calls `nand_scan()`.

During commands, the raw NAND core drives `cmd_ctrl`; the driver updates CLE/ALE/CE bits in `FLASHCTL` and writes command bytes to `FLASHIO`. Readiness is reported from the `FLRYBY` bit. ECC is reset before each operation by writing `ECCCLRR`; calculation reads three ECC-related registers, inverts the parity fields, and uses `rawnand_sw_hamming_correct` for correction.

After scan, the device is named `sharpsl-nand` and registered through `mtd_device_parse_register()` with platform-provided partition information. Remove unregisters MTD, cleans up NAND, unmaps IO, and frees memory.

## Dependencies

- Raw NAND legacy callbacks and software Hamming correction helper.
- Sharp SL platform data from `linux/mtd/sharpsl.h`.
- Static platform device resources; no OF match table is present.
- MTD partition parser and static partition registration support.

## Integration Points

- The board file must provide platform data and a memory resource. Without platform data, probe fails with `-EINVAL`.
- The OOB layout is not calculated locally; it is injected by the platform data and applied before scanning.
- The hardware ECC block only calculates syndrome bytes; actual correction is delegated to the NAND core's Hamming helper.

## Risks

- The driver is tightly tied to legacy Sharp platform data and cannot bind from device tree.
- ECC parameters are fixed to 256-byte steps, 3 bytes, and 1-bit strength. A mismatched flash/OOB layout from platform data will cause bad ECC placement.
- Control-bit inversion in `sharpsl_nand_hwcontrol()` is board-specific and easy to break if generalized.
- Memory management is manual `kzalloc_obj()`/`kfree()` and `ioremap()`/`iounmap()`, so probe error paths must stay balanced.

## Test/Build Signals

- Build requires the Sharp SL platform header and raw NAND/MTD partition support.
- Runtime validation should include read ID, ready/busy transitions, 256-byte ECC calculation, partition parsing, and bad-block marker behavior.
- The primary observable failures are missing platform data, IO mapping failure, NAND scan failure, and MTD registration failure.
