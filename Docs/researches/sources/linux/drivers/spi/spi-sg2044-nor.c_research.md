# Research: sources/linux/drivers/spi/spi-sg2044-nor.c

## Purpose

This file implements the Sophgo SG2044/SG2042 SPI NOR flash memory controller as a SPI memory host. It handles command-only operations, register-style operations, reads split into 64 KiB chunks, writes through the hardware FIFO, and chip-specific FIFO/option behavior.

## Important APIs and Data Structures

- `struct sg2044_spifmc` stores the SPI controller, MMIO base, device, mutex, clock, and chip-info pointer.
- `struct sg204x_spifmc_chip_info` captures whether the optional register exists and the read-FIFO interrupt trigger level.
- `sg2044_spifmc_mem_ops` exposes only `.exec_op`.
- Helper groups cover interrupt polling, FIFO pointer polling, transfer CSR initialization, read/write/cmd operations, and register-style operations.

## Control Flow

Probe allocates a SPI host, enables the AHB clock, maps registers, initializes controller capabilities, initializes a mutex, reads chip-specific match data, initializes hardware registers, and registers the SPI controller.

`sg2044_spifmc_exec_op()` serializes operations with a mutex. If an operation has no address bytes it uses `sg2044_spifmc_trans_reg()` for register-like commands. Addressed operations dispatch to read, write, or command-only flows. Reads are split into at most 64 KiB pieces; each piece programs command/address/dummy bytes into FIFO, starts RX mode, waits for FIFO and transfer-done interrupts, and copies bytes out. Writes similarly push command/address/dummy bytes, start TX mode, wait for FIFO empty space, and write chunks.

## Dependencies

The driver depends on SPI memory APIs, platform probing, OF match data, clocks, MMIO accessors, mutexes, bitfield helpers, and `readl_poll_timeout()` for FIFO and interrupt status polling.

## Integration Points

Compatible strings `"sophgo,sg2044-spifmc-nor"` and `"sophgo,sg2042-spifmc-nor"` select chip info. The controller exposes one chip select, 8-bit words, dual/quad TX/RX mode bits, and SPI memory operations. It does not use runtime PM and sets `auto_runtime_pm` false.

## Risks

`sg2044_spifmc_trans()` ignores return values from read/write/command helpers, and `sg2044_spifmc_exec_op()` always returns zero after dispatch, so hardware timeouts may be hidden from the SPI memory caller. The implementation does not validate unsupported bus widths despite advertising dual/quad mode bits. FIFO polling assumes the low nibble of `SPIFMC_FIFO_PT` reports exact transfer size. Register command handling has opcode-specific behavior for status-register writes.

## Test and Build Signals

The file registers through `module_platform_driver(sg2044_nor_driver)`. Probe validates clock enable, MMIO mapping, match data, mutex initialization, and controller registration. Runtime hardware-failure signals are present as poll timeouts in helper functions, but some are not propagated by the top-level exec path.
