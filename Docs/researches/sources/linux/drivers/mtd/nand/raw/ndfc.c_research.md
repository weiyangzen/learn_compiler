# Research: sources/linux/drivers/mtd/nand/raw/ndfc.c

## Purpose

`ndfc.c` is an Open Firmware platform driver for the IBM/EP440 NDFC NAND Flash Controller. It maps controller registers, wires a single raw NAND chip into the legacy raw NAND interface, provides simple hardware Hamming ECC calculation, configures chip select and bank settings from device tree, scans the chip, and registers the resulting MTD device.

## Important APIs/Data Structures

- `struct ndfc_controller` stores the platform device, MMIO base, embedded `nand_chip`, chip-select number, and `nand_controller`.
- `ndfc_select_chip()`, `ndfc_hwcontrol()`, and `ndfc_ready()` implement legacy chip-select, command/address latch, and ready callbacks.
- `ndfc_enable_hwecc()` and `ndfc_calculate_ecc()` implement host-side hardware ECC integration.
- `ndfc_read_buf()` and `ndfc_write_buf()` transfer page-aligned buffers through 32-bit big-endian data accesses.
- `ndfc_probe()` and `ndfc_remove()` implement platform-driver lifecycle.

## Control Flow

Probe reads the device-tree `reg` property to determine chip select, validates it against `NDFC_MAX_CS`, initializes the per-CS static controller object, maps the controller registers, builds the controller configuration register from chip select and optional `ccr`, optionally writes `bank-settings`, and calls `ndfc_chip_init()`.

Chip initialization fills legacy raw NAND callbacks and I/O addresses, assigns on-host ECC callbacks and parameters, records controller data, binds the first child node as the flash node, creates an MTD name, scans one chip with `nand_scan()`, and registers it with `mtd_device_register()`. Removal unregisters MTD, runs `nand_cleanup()`, and frees the allocated name.

## Dependencies

The driver depends on raw NAND and MTD APIs, Open Firmware node/property helpers, platform-device infrastructure, big-endian MMIO accessors, and NDFC register definitions from `<linux/mtd/ndfc.h>`. It uses legacy NAND core callbacks rather than `exec_op`.

## Integration Points

Device tree provides the controller node, `compatible = "ibm,ndfc"`, the `reg` tuple, optional `ccr`, optional `bank-settings`, and a child flash node. The raw NAND core consumes the filled legacy callbacks and ECC settings. MTD users see a registered device named from the platform device and flash child node.

## Risks

The driver comment says the hardware supports multiple chips, but this implementation supports only one chip per controller object and uses a static array indexed by chip select. Buffer routines assume page-aligned lengths divisible by four. Register access is big-endian for control/data paths, so wrong accessor use would corrupt command or data streams. Probe maps registers manually with `of_iomap()` and remove does not visibly unmap them in this file, making resource cleanup dependent on probe failure paths and platform lifetime.

## Test/Build Signals

Build signals include successful compilation of the `ndfc` platform driver and resolution of NDFC register macros. Runtime signals include probe success on `ibm,ndfc` nodes, `nand_scan()` completion, registered MTD device, correct ECC correction through `rawnand_sw_hamming_correct`, and working page reads/writes through the 32-bit data FIFO.
