# Research: sources/linux/drivers/spi/spi-sun6i.c

## Purpose
`spi-sun6i.c` implements a platform SPI controller driver for Allwinner A31-family SPI IP, including compatible variants with 128-byte or 64-byte FIFOs and an R329/A523-style mode table with dual/quad data-bit support. It registers a `spi_controller`, drives chip-select, programs clocking and transfer counters, and supports both interrupt-driven PIO and DMA-backed transfers.

## Important APIs/Data Structures
The main private state is `struct sun6i_spi`, which stores the controller, MMIO base, FIFO DMA addresses, AHB/module clocks, reset control, completion objects, current TX/RX buffers, remaining length, and SoC config. `struct sun6i_spi_cfg` supplies FIFO depth, clock-control behavior, and additional supported `mode_bits`.

Key SPI callbacks are `sun6i_spi_set_cs()`, `sun6i_spi_transfer_one()`, `sun6i_spi_can_dma()`, and `sun6i_spi_max_transfer_size()`. Hardware helpers wrap MMIO reads/writes, FIFO fill/drain, FIFO count extraction, DMA descriptor setup, and interrupt masking. Probe uses Linux platform, clock, reset, DMAengine, runtime PM, and SPI controller APIs.

## Control Flow
`sun6i_spi_probe()` allocates the controller, maps registers, requests the IRQ, reads match data, installs SPI callbacks, acquires clocks/reset, optionally requests TX/RX DMA channels, resumes hardware, enables runtime PM, then registers the controller. `sun6i_spi_transfer_one()` clears pending interrupts, resets FIFOs, chooses PIO or DMA, configures mode bits, sample timing, clock dividers, burst/transmit counters, FIFO thresholds, and transfer-complete interrupts, then starts exchange with `SUN6I_TFR_CTL_XCH`.

PIO transfers seed and drain FIFOs through `sun6i_spi_fill_fifo()` and `sun6i_spi_drain_fifo()` in `sun6i_spi_handler()`. DMA transfers arm slave SG descriptors for TX/RX and still wait for the hardware transfer-complete interrupt; RX DMA completion is separately awaited after peripheral completion.

## Dependencies
The driver depends on `linux/spi/spi.h`, MMIO helpers, `clk`, `reset`, `pm_runtime`, platform resources, IRQs, OF match data, DMAengine, and bitfield macros. Device-tree compatibles select `sun6i_a31_spi_cfg`, `sun8i_h3_spi_cfg`, or `sun50i_r329_spi_cfg`.

## Integration Points
It integrates as platform driver `sun6i-spi` and exposes a standard SPI host with four chip selects, 8-bit words only, GPIO descriptor CS support, runtime autosuspend, optional DMA channels named `tx` and `rx`, and OF compatibles for Allwinner SoCs. SPI core calls `transfer_one`; DMA mapping is coordinated through the SPI transfer SG tables prepared by the core.

## Risks
The source contains a duplicated `if (tfr->tx_buf) {` in `sun6i_spi_prepare_dma()`, which is a build-risk signal in this snapshot. DMA is used only when both channels are present and transfer length exceeds FIFO depth; partial DMA availability falls back to PIO but still requires careful cleanup on probe deferral. Transfer timeout logic terminates both DMA channels on error, so false timeouts can disrupt in-flight descriptors. Clock configuration differs by `has_clk_ctl`, making SoC match data correctness critical. Dual/quad support is limited to the config mode bits and burst-control programming paths.

## Test/Build Signals
Build signals include successful compilation of the duplicated TX-buffer block, SoC match data coverage, and DMAengine API compatibility. Runtime signals are successful probe with `"ahb"` and `"mod"` clocks, reset deassertion, IRQ request, optional DMA channel acquisition, SPI loopback/flash transfers below and above FIFO depth, RX-only/TX-only behavior, dual/quad transfers on R329-style configs, and suspend/resume cycling through runtime PM.
