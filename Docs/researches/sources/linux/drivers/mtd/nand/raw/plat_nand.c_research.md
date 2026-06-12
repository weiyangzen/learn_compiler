# Research: sources/linux/drivers/mtd/nand/raw/plat_nand.c

## Purpose

`plat_nand.c` is a generic platform-data raw NAND driver. It lets board code provide the low-level NAND control callbacks and chip options while the driver handles resource mapping, optional READY GPIO support, NAND scan, MTD partition parsing, and cleanup.

## Important APIs/Data Structures

- `struct plat_nand_data` embeds the controller, chip, mapped IO base, and optional READY GPIO.
- `struct platform_nand_data` from `linux/mtd/platnand.h` supplies `chip` and `ctrl` configuration blocks.
- `plat_nand_gpio_dev_ready()` reads an optional `"ready"` GPIO and overrides platform `dev_ready` when present.
- `plat_nand_attach_chip()` defaults unspecified software ECC algorithm to Hamming.
- Probe copies platform callbacks into `chip->legacy` and ORs platform chip and BBT options into the NAND chip.

## Control Flow

Probe rejects missing platform data or invalid `nr_chips`, allocates `plat_nand_data`, obtains an optional READY GPIO, initializes the controller, maps the memory resource, assigns legacy callbacks/options from platform data, optionally invokes `pdata->ctrl.probe()`, sets default soft ECC, scans `nr_chips`, and registers partitions through `mtd_device_parse_register()`. On registration or scan failure, it calls `nand_cleanup()` as needed and then the platform remove hook. Remove unregisters the MTD, cleans the NAND chip, and calls the platform remove hook.

## Dependencies

This file depends on legacy board platform data, raw NAND legacy callbacks, optional GPIO descriptors, platform memory resources, and MTD partition parsers. OF matching exists only for `"gen_nand"`; practical configuration still requires platform data.

## Integration Points

- Platform driver name and alias: `gen_nand`.
- Optional device-tree compatible: `gen_nand`.
- Board-specific hooks are `pdata->ctrl.probe`, `remove`, `cmd_ctrl`, `dev_ready`, `select_chip`, `read_buf`, and `write_buf`.
- MTD partition sources include `pdata->chip.part_probe_types` and static partitions from platform data.

## Risks

- The driver cannot operate without `platform_nand_data`, even if an OF node matches.
- Correctness depends on externally supplied callbacks; this file does not validate callback completeness.
- If both a READY GPIO and platform `dev_ready` exist, the GPIO wins.
- Error paths call platform `remove` after a platform `probe` failure or later failure, so board hooks must tolerate partial setup.
- This is legacy glue and does not implement `exec_op`.

## Test/Build Signals

- Build requires raw NAND, platform-device support, GPIO consumer APIs, and `linux/mtd/platnand.h`.
- Runtime signals are successful board hook invocation, NAND scan across `nr_chips`, partition parser results, READY GPIO behavior, and clean remove after partial probe failure.
