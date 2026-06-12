# Research: sources/linux/drivers/spi/spi-rockchip.c

## Purpose

This file implements the generic Rockchip SPI controller driver. It supports host and target mode, native and GPIO chip selects, interrupt-driven PIO transfers, optional DMA transfers, runtime/system PM, and limited target abort handling when chip select becomes inactive.

## Important APIs and Data Structures

- `struct rockchip_spi` stores clocks, MMIO registers, DMA register bus addresses, current transfer pointers and counters, FIFO depth, clock rate, bytes-per-word, sample delay, target-abort state, and chip-select capability flags.
- Controller callbacks include `set_cs`, `setup`, `transfer_one`, `can_dma`, `handle_err`, `max_transfer_size`, and optional `target_abort`.
- DMA state is tracked with atomic `RXDMA` and `TXDMA` flags so callbacks can finalize only after both directions complete.
- Register fields describe controller mode, transfer direction, word size, chip-select polarity, FIFO thresholds, interrupt status, and DMA enable bits.

## Control Flow

Probe decides host versus target allocation from `spi-slave`, maps registers, enables APB and SPI clocks, requests the IRQ, computes FIFO depth from the hardware version, configures runtime PM, fills controller limits and callbacks, requests optional TX/RX DMA channels, then registers the controller.

`rockchip_spi_transfer_one()` validates buffers and length, computes bytes per word, configures control registers and baud divisor, then starts either DMA or IRQ PIO. The IRQ path preloads TX FIFO, enables RX-full interrupt, drains RX in the ISR, and finalizes once all words are received. The DMA path prepares RX before TX, enables DMA in hardware, and finalizes from DMA callbacks when all active directions complete.

## Dependencies

The driver depends on the SPI core, DMA engine, clocks, platform devices, OF properties, pinctrl PM helpers, runtime PM, scatterlists, and MMIO register accessors. Target abort uses DMA residue reporting and controller FIFO draining.

## Integration Points

OF compatible entries cover many Rockchip SoCs. `num-cs`, `spi-slave`, and `rx-sample-delay-ns` affect controller behavior. The driver exposes GPIO chip-select descriptors in host mode and `SPI_NO_CS` plus `target_abort` in target mode. PM callbacks use `spi_controller_suspend()` and runtime clock gating.

## Risks

Target abort behavior is tightly coupled to DMA state and RX FIFO residue accounting. Active-high native CS is rejected unless the detected hardware version supports it, so board descriptions must match hardware. DMA is used for transfers at least FIFO-sized; below that the IRQ path relies on RX threshold behavior and careful end-of-transfer threshold adjustment. The runtime PM reference in `set_cs()` assumes calls are balanced around real CS transitions.

## Test and Build Signals

The module registers with `module_platform_driver(rockchip_spi_driver)`. Probe validates clocks, IRQ, FIFO depth, DMA deferral, and controller registration. Transfer diagnostics include no-buffer errors, too-long transfer errors, busy-controller warnings, DMA preparation failures, and controller cleanup via `handle_err`.
