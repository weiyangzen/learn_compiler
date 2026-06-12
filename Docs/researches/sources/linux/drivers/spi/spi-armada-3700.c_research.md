# Research: sources/linux/drivers/spi/spi-armada-3700.c

## Purpose
`spi-armada-3700.c` is the Marvell Armada-3700 SPI controller driver. It supports standard SPI transfers, dual/quad data lanes, FIFO-based half-duplex transfers, and a non-FIFO full-duplex path.

## Important APIs and Data Structures
- `struct a3700_spi` keeps the host, MMIO base, clock, IRQ, buffers, remaining length, current byte width, wait mask, and completion.
- Register helpers `spireg_read()` and `spireg_write()` wrap MMIO.
- Configuration helpers set chip select, pin mode, FIFO mode, CPOL/CPHA, clock prescaler, byte length, FIFO thresholds, and header counters.
- Transfer callbacks are `a3700_spi_prepare_message()`, `a3700_spi_transfer_one()`, `a3700_spi_unprepare_message()`, and `a3700_spi_set_cs()`.

## Control Flow
Probe reads `num-cs`, allocates the SPI host, maps registers, gets the IRQ and prepared clock, computes speed limits, resets and initializes the controller, requests the IRQ, and registers the host.

Message preparation enables the clock, flushes FIFOs, and programs the SPI mode. `a3700_spi_transfer_setup()` programs speed and initializes transfer buffers. Full-duplex transfers disable FIFO mode and perform a polling loop that writes one or four bytes, waits for `XFER_DONE`, reads incoming data, and advances pointers. Half-duplex transfers use FIFO mode: thresholds and lane width are configured, a header helper emits 1-3 leading TX bytes to align later FIFO writes, read transfers program `DIN_CNT`, write transfers set `RW_EN`, and the loop waits for FIFO-ready interrupts before filling or draining. Completion waits use edge-trigger-aware status prechecks to avoid missed interrupts. Transfer stop/abort paths clear `XFER_START`, assert `XFER_STOP` when needed, and flush FIFOs on errors.

## Dependencies
- Linux SPI core for host callbacks, dual/quad mode flags, and transfer finalization.
- Clock framework, completions, IRQs, OF/platform APIs, and pinctrl headers.
- Device-tree compatible `marvell,armada-3700-spi` plus a required `num-cs` property.

## Integration Points
- Built through `CONFIG_SPI_ARMADA_3700` as `spi-armada-3700.o`.
- Host advertises `SPI_MODE_3`, 8- and 32-bit word sizes, and dual/quad RX/TX mode bits.
- Native chip-select control is handled through bits shifted from `A3700_SPI_EN`.
- FIFO and non-FIFO paths share the same per-transfer buffer fields in `struct a3700_spi`.

## Risks
- FIFO write path casts `tx_buf` to `u32 *`; the header alignment logic reduces misaligned lengths but unaligned buffer addresses may still be architecture-sensitive.
- `a3700_spi_wait_completion()` sets `wait_mask = 0` before the post-timeout status double-check, so the intended second check cannot match; timeout handling may be harsher than the comment suggests.
- Full-duplex waits spin with `cpu_relax()` and no explicit timeout.
- Clock prescaler programming does not report when the requested speed is outside exact hardware limits.
- Several paths return directly on timeout before `spi_finalize_current_transfer()` in the FIFO function's common `out` path, relying on SPI core behavior can be fragile if changed.

## Test and Build Signals
- Build signal: `CONFIG_SPI_ARMADA_3700` selects `spi-armada-3700.o`.
- Probe requires MMIO, IRQ, clock, and a valid `num-cs`.
- Tests should cover TX-only, RX-only, full-duplex, non-4-byte-aligned writes, short reads, dual/quad lane settings, FIFO timeout/abort, and suspend/resume interactions through message prepare/unprepare clock control.
