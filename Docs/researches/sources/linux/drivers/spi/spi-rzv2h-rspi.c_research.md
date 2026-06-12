# Research: sources/linux/drivers/spi/spi-rzv2h-rspi.c

## Purpose

This file implements the newer Renesas RZ/V2H, RZ/G3L, and RZ/T2H RSPI controller. It supports host mode, variable bits per word from 4 to 32, PIO and optional DMA transfers, clock-source selection, and SoC-specific clock-search policies.

## Important APIs and Data Structures

- `struct rzv2h_rspi_priv` stores controller, SoC info, platform device, MMIO base, clocks, wait queue, current word size, IRQ, clock programming state, status, and DMA callback state.
- `struct rzv2h_rspi_info` selects clock-search functions, required TCLK name, FIFO size, and clock count.
- `struct rzv2h_rspi_best_clock` carries the candidate clock, rate, error, actual SPI frequency, BRDV, and SPR.
- Controller callbacks include `prepare_message`, `unprepare_message`, `transfer_one`, and `can_dma`.

## Control Flow

Probe allocates a host, gets match data, maps registers, obtains all enabled clocks, selects TCLK and optional PCLK, deasserts two optional resets, requests the RX IRQ, configures controller capabilities, requests optional TX/RX DMA channels, then registers the controller.

`prepare_message()` disables SPE, finds the minimum requested transfer speed, calculates bytes per word, searches and programs the best clock only when speed changes, writes SPBR/SPCR/SPPCR/SPCMD/SSLP/FIFO threshold registers, clears FIFOs, and enables SPE. `transfer_one()` chooses DMA when the SPI core mapped the transfer for DMA, otherwise PIO sends one word and waits for RX-full per word. DMA submits RX and TX descriptors, disables the RX IRQ during DMA, waits up to one second for the RX callback, then synchronizes or terminates DMA.

## Dependencies

The driver depends on clocks, reset controls, DMA engine, interrupts, wait queues, SPI internals, bitfield helpers, log2/math helpers, OF/property matching, and MMIO accessors.

## Integration Points

Compatible strings select `rzg3l_info`, `rzv2h_info`, or `rzt2h_info`. The controller exposes four chip selects, CPOL/CPHA, CS-high, LSB-first, loopback, and `SPI_CONTROLLER_MUST_RX | SPI_CONTROLLER_MUST_TX`. DMA is optional and only used above the SoC FIFO-size threshold.

## Risks

PIO assumes both TX and RX buffers are present because the controller advertises MUST_TX and MUST_RX. DMA setup returns `-EAGAIN` for descriptor unavailability and marks the transfer for retry via `SPI_TRANS_FAIL_NO_START`, so correctness depends on SPI core fallback behavior. The generated `rzv2h_rspi_rx_u8()` macro uses `readl` and narrows to `u8`, which is deliberate-looking but worth scrutiny on register access width-sensitive hardware.

## Test and Build Signals

The platform driver registers as `"rzv2h_rspi"` through `module_platform_driver()`. Probe checks exact clock count, clock names, resets, RX IRQ, optional DMA deferral, and controller registration. Runtime test signals include timeout from `rzv2h_rspi_wait_for_interrupt()`, DMA timeout, and registration failure logging.
