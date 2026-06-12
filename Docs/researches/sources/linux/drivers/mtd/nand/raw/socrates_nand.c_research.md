# Research: sources/linux/drivers/mtd/nand/raw/socrates_nand.c

## Purpose

`socrates_nand.c` is a raw NAND driver for the Socrates board FPGA NAND interface. It drives command, address, read, and write cycles by writing big-endian command words into an FPGA register window.

## Important APIs/Data Structures

- `struct socrates_nand_host` embeds a `nand_controller`, a `nand_chip`, the FPGA IO base, and a device pointer.
- FPGA command macros encode command/address/read/write cycles in bits 31:28, a busy bit in bit 15, and byte data in bits 23:16.
- Legacy NAND callbacks are `socrates_nand_cmd_ctrl()`, `socrates_nand_read_byte()`, `socrates_nand_read_buf()`, `socrates_nand_write_buf()`, and `socrates_nand_device_ready()`.
- `socrates_ops.attach_chip` defaults soft ECC to Hamming when the NAND core did not already select an algorithm.

## Control Flow

Probe allocates the host with devm memory, maps the first OF resource with `of_iomap()`, initializes the NAND controller, links controller data and the flash node, fills legacy callbacks, sets a 20 microsecond chip delay, and defaults the ECC engine to software. It then scans one target and registers the resulting MTD device.

Command control chooses FPGA command or address mode from `NAND_CLE`; chip enable is represented by `FPGA_NAND_ENABLE`. Buffer writes emit one FPGA write per byte, and reads first select read mode then fetch each byte from the data field of the big-endian register. Ready/busy returns ready when `FPGA_NAND_BUSY` is clear.

Remove unregisters MTD, calls `nand_cleanup()`, and unmaps the FPGA window.

## Dependencies

- Device tree binding with compatible `abb,socrates-nand`.
- OF address mapping and platform driver infrastructure.
- Raw NAND legacy callbacks and MTD registration.
- Big-endian IO accessors `out_be32()` and `in_be32()`.

## Integration Points

- The device tree node is both the controller node and the flash node passed to `nand_set_flash_node()`.
- Higher layers see a standard MTD device named `socrates_nand`.
- ECC is intentionally software by default, so controller integration is limited to bus-cycle generation.

## Risks

- The FPGA interface is byte-at-a-time and legacy-callback based, so throughput is expected to be low.
- `chip_delay` is a TODO-derived constant rather than timing-calculated from hardware data.
- `of_iomap()` is manually undone; probe errors after mapping must preserve cleanup.
- The driver supports one chip only through `nand_scan(nand_chip, 1)`.

## Test/Build Signals

- Build requires raw NAND, MTD, OF, and platform driver support.
- Runtime tests should cover command/address sequencing, ready/busy polarity, byte-buffer transfers, software ECC selection, scan/register/remove paths, and MTD reads/writes.
- Key failure logs include IO remap failure and scan/register errors propagated from NAND and MTD core.
