# Research: sources/linux/drivers/spmi/spmi-apple-controller.c

## Purpose
This file implements the Apple SoC SPMI controller driver used by Apple platforms such as t8103 and generic Apple SPMI compatibles. It provides SPMI read and write command callbacks using a compact MMIO command/response FIFO interface.

## Important APIs/data structures
`struct apple_spmi` contains the MMIO register base. `apple_spmi_pack_cmd()` builds the controller command word from opcode, slave ID, slave address, and transfer length. `apple_spmi_wait_rx_not_empty()` polls status until the RX FIFO contains a response. `spmi_read_cmd()` and `spmi_write_cmd()` implement the SPMI controller callbacks. `apple_spmi_probe()` allocates/registers the controller.

Important constants are `SPMI_STATUS_REG`, `SPMI_CMD_REG`, `SPMI_RSP_REG`, `SPMI_RX_FIFO_EMPTY`, and the polling interval/timeout definitions. The platform driver is named `apple-spmi` and matches `"apple,t8103-spmi"` and `"apple,spmi"`.

## Control flow
Probe allocates a devm-managed SPMI controller, retrieves private data, maps the first platform MMIO resource with `devm_platform_ioremap_resource()`, copies the OF node to the controller device, assigns read/write callbacks, and registers the controller through `devm_spmi_controller_add()`.

Reads pack and write a command word, wait until the response FIFO is not empty, discard the first response word as SPMI reply status, then read enough response words to fill the requested byte buffer four bytes at a time in little-endian byte order. Writes pack and write the command word, stream up to four payload bytes per command-register write, wait for a response, discard the response word, and return success or poll error.

## Dependencies
The driver depends on platform devices, OF matching, MMIO accessors, `readl_poll_timeout()`, SPMI framework/devres APIs, module platform-driver helpers, and the generic SPMI command callback contract.

## Integration points
The SPMI core invokes the registered `read_cmd` and `write_cmd` callbacks for child SPMI devices. Device tree supplies the compatible string and MMIO resource. The driver integrates with devres so controller removal and MMIO unmapping are tied to the platform device lifetime.

## Risks
The driver does not validate opcode or transfer length locally; it assumes the SPMI core provides legal operations and lengths. The command pack expression ORs `opc` with `(len - 1)` in overlapping low bits, so correctness depends on the hardware command encoding matching this compact layout. The write loop uses bitwise `&` in the inner loop condition instead of logical `&&`; because both operands are boolean-like comparisons it works, but it evaluates both sides unconditionally. Completion only waits for RX FIFO not empty and discards status without decoding error information, so hardware NACK/error details may be lost.

## Test/build signals
Build coverage requires `CONFIG_SPMI_APPLE` with `ARCH_APPLE || COMPILE_TEST` and the SPMI devres helpers. Runtime signals include binding to the Apple compatibles, successful MMIO resource mapping, controller registration, RX FIFO poll completion within five polling intervals, correct byte order for multi-byte reads/writes, and visible timeout errors when the FIFO remains empty.
