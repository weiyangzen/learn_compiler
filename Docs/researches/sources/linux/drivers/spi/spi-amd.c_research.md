# Research: sources/linux/drivers/spi/spi-amd.c

## Purpose
This file implements the shared AMD SPI controller driver for ACPI platform devices and the common controller logic used by the PCI HID2 wrapper. It supports generic half-duplex SPI messages through a FIFO path and SPI memory operations through indexed register programming or HID2 DMA-assisted page operations.

## Important APIs/Data Structures
- `struct amd_spi` holds MMIO base, optional coherent DMA buffer, hardware version, and cached speed.
- `enum amd_spi_versions` distinguishes AMDI0061, AMDI0062, and AMDI0063/HID2 behavior.
- `amd_spi_mem_ops` implements `.exec_op`, `.adjust_op_size`, and `.supports_op` for `spi-mem`.
- `amd_spi_probe_common()` initializes `struct spi_controller` fields and is exported for the PCI wrapper.
- Frequency tables map requested speeds to controller register encodings.

## Control Flow
Platform probe maps the MMIO resource, derives hardware version from ACPI match data, and calls common probe. Common probe sets chip-select count, dual/quad capability flags, half-duplex mode, speed range, generic message hooks, memory hooks, and registers the controller; HID2 setup then allocates a 4K-aligned coherent buffer and programs HID interrupt/memory controls. Generic SPI messages select the chip, flatten transfers into opcode/TX/RX counts, execute the opcode, read back FIFO data, clear chip select, and finalize the message. `spi-mem` operations set per-op speed, optionally configure 4-byte address mode, then dispatch to input or output helpers. HID2 read/write commands can use dedicated HID DMA registers for larger SPI-NAND-style page traffic.

## Dependencies
The file depends on ACPI/platform probing, MMIO accessors, DMA coherent allocation, `read*_poll_timeout()`, SPI core, and SPI memory APIs. Kconfig requires PCI, SPI memory support, and SPI master/X86/compile-test coverage.

## Integration Points
The ACPI IDs `AMDI0061`, `AMDI0062`, and `AMDI0063` bind platform devices. `spi-amd-pci.c` uses the exported common probe for HID2 PCI discovery. The SPI-NOR/SPI-NAND layers interact through `spi-mem`, while generic clients can use normal SPI messages within FIFO limits.

## Risks
FIFO transfers mutate `xfer->len` when extracting the opcode from the first TX transfer, which is unusual for SPI controller drivers and can surprise future changes. HID2 support has special limits: 4K DMA reads/writes for selected read/page-program commands and 64-byte index mode otherwise. Several HID polling calls do not propagate timeout return values in the helper body, so failures may only surface as incorrect data. Address and dummy handling are highly opcode-specific.

## Test/Build Signals
Compile should verify both platform and PCI wrappers under `CONFIG_SPI_AMD`. Runtime validation should cover ACPI and PCI HID2 probes, generic FIFO messages, SPI-NOR reads with 3-byte and 4-byte opcodes on V2, HID2 page reads/writes, and speed changes across the frequency table. Controller registration errors and DMA allocation failure are returned from common probe.
