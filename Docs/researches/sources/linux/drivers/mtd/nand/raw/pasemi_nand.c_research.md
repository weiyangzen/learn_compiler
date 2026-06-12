# Research: sources/linux/drivers/mtd/nand/raw/pasemi_nand.c

## Purpose

`pasemi_nand.c` drives the PA Semi PWRficient on-chip localbus NAND interface. It is a legacy raw NAND platform driver that maps the NAND window from device tree, finds a PA Semi PCI localbus control device for ready/status access, wires command/address/data callbacks, uses flash-based bad-block tables, and registers one MTD NAND device.

## Important APIs/Data Structures

- `struct pasemi_ddata` owns the embedded `nand_chip`, `nand_controller`, and `lpcctl` I/O port address.
- `pasemi_read_buf()` and `pasemi_write_buf()` copy NAND data via `memcpy_fromio()` and `memcpy_toio()` in chunks no larger than `0x800`.
- `pasemi_hwcontrol()` writes commands through CLE/ALE offset pins and flushes posted writes with `eieio()` and an `inl()` from `lpcctl`.
- `pasemi_device_ready()` checks the `LBICTRL_LPCCTL_NR` ready bit in the PCI localbus control register.
- `pasemi_attach_chip()` sets soft ECC algorithm to Hamming when the NAND core selected software ECC without a specific algorithm.

## Control Flow

Probe converts OF address index 0 into a resource, allocates `pasemi_ddata`, initializes the NAND controller, maps NAND IO with `of_iomap()`, finds PCI vendor/device `PCI_VENDOR_ID_PASEMI:0xa008`, requests the LPC control I/O region, installs legacy NAND callbacks, sets `NAND_BBT_USE_FLASH`, chooses default software ECC, scans one chip, and registers the MTD. Error paths release the I/O region, unmap NAND IO, and free private memory. Remove unregisters the MTD, cleans up NAND, releases `lpcctl`, unmaps IO, and frees the allocation.

## Dependencies

This file depends on OF address translation, platform devices, PCI lookup and I/O-port access, PA Semi localbus control semantics, raw NAND legacy callbacks, and PowerPC-style I/O ordering via `eieio()`.

## Integration Points

- Device-tree compatible: `pasemi,localbus-nand`.
- The PCI localbus controller is found dynamically and supplies the ready bit, separate from the platform NAND node.
- NAND core integration is via legacy `cmd_ctrl`, `dev_ready`, `read_buf`, and `write_buf`.
- MTD registration uses no static partition table in this file.

## Risks

- Probe depends on a separate PCI device being present and discoverable; without it, NAND probing fails.
- The driver manually allocates with `kzalloc_obj()` and manual cleanup rather than devm-managed lifetime.
- CLE/ALE offsets are hard-coded to pins 15 and 14.
- Only one chip is scanned.
- The `pasemi_hwcontrol()` `else` path treats non-CLE commands as ALE writes, so NAND core control flags must match expectations.

## Test/Build Signals

- Build requires raw NAND, OF, PCI, and PA Semi platform support.
- Probe success should log the NAND flash resource and LPC control address.
- Hardware tests should validate ready polling, command/address cycles, flash BBT persistence, and clean remove/reprobe resource handling.
