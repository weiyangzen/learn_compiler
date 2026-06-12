# Research: sources/linux/drivers/mtd/nand/raw/ams-delta.c

## Purpose

`ams-delta.c` is a GPIO-driven raw NAND controller driver for the Amstrad E3/Delta platform. It bit-bangs command, address, data, chip-enable, read-enable, write-enable, write-protect, and ready/busy signals through GPIO descriptors and registers a single raw NAND chip with the MTD subsystem.

## Important APIs/Data Structures

The main state is `struct gpio_nand`, embedding `struct nand_controller` and `struct nand_chip` plus GPIO descriptors for `rdy`, `nce`, `nre`, `nwp`, `nwe`, `ale`, `cle`, and an optional data GPIO array. It stores `tRP`, `tWP`, current data direction, and byte-level I/O callbacks. NAND controller ops are `gpio_nand_exec_op()`, `gpio_nand_attach_chip()`, and `gpio_nand_setup_interface()`. Platform entry points are `gpio_nand_probe()` and `gpio_nand_remove()`.

## Control Flow

Probe allocates state, binds the NAND chip to the controller data, requests all GPIOs, installs byte I/O callbacks either from the data GPIO array or platform-specific probe data, initializes `nand_controller`, releases write protection, sets the default ECC engine to software, scans one NAND target, and registers MTD partitions. The `exec_op` hook asserts chip select, walks each NAND operation instruction, toggles CLE/ALE for commands and addresses, transfers data bytes through GPIO helpers, waits for ready through an RDY GPIO or soft wait, and deasserts chip select. Interface setup converts SDR timing requirements into nanosecond read/write pulse widths. Remove reapplies write protection, unregisters MTD, and calls `nand_cleanup()`.

## Dependencies

The file depends on GPIO descriptor APIs, raw NAND operation parser types from `<linux/mtd/rawnand.h>`, `nand-gpio` wait helpers, MTD registration, optional platform data from `<linux/mtd/nand-gpio.h>`, OF/platform matching, and software ECC support through the NAND core.

## Integration Points

It is selected by `CONFIG_MTD_NAND_AMS_DELTA` and matched as the `ams-delta-nand` platform driver. It integrates with the raw NAND core through `struct nand_controller_ops` and `nand_scan()`, with board data through optional platform-data probe callbacks, and with MTD users through `mtd_device_register()`.

## Risks

GPIO polarity and initial values are critical because the driver manually controls write protect and chip select. The FIXME notes that write protection is released before `nand_scan()` because the NAND core lacks a generic WP handoff. Missing `nwe` with data GPIOs makes writes impossible. Timing is coarse nanosecond delays based on SDR minima and may not cover all board-level signal constraints. Byte-by-byte GPIO I/O is slow and sensitive to direction switching.

## Test/Build Signals

Build signals include successful compilation with GPIOLIB or `COMPILE_TEST` and raw NAND enabled. Runtime signals include successful GPIO acquisition, no "incomplete device configuration" errors, `nand_scan()` detecting the chip, default Hamming soft ECC when unspecified, MTD partition registration, correct RDY or soft-wait behavior, and write protection being restored on removal.
