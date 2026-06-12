# Research: sources/linux/drivers/spi/spi-cadence.c

## Purpose
Provides the Cadence SPI controller driver for host and target modes. It manages register-level FIFO transfers, chip-select control, clock mode/frequency programming, interrupts, runtime PM, and optional reset handling for Cadence/Xilinx-style SPI IP.

## Important APIs/Data Structures
`struct cdns_spi` stores MMIO base, clocks, current speed, TX/RX buffer cursors, remaining word counts, bytes-per-word, decoded-CS flag, FIFO depth, and reset control. Important callbacks are `cdns_prepare_message`, `cdns_transfer_one`, `cdns_prepare_transfer_hardware`, `cdns_unprepare_transfer_hardware`, `cdns_spi_chipselect`, and `cdns_target_abort`.

## Control Flow
Probe chooses host or target allocation from the `spi-slave` DT property, maps registers, enables clocks, toggles reset, configures runtime PM for host mode, reads `num-cs` and `is-decoded-cs`, detects FIFO depth, initializes hardware, requests IRQ, fills controller callbacks, and registers. Host transfers program baud and mode, derive word size, preload the TX FIFO, enable TX-overwater/mode-fault interrupts, then the ISR drains RX, fills TX, lowers threshold near the end, and finalizes. Target mode uses the same FIFO machinery but leaves clock/CS decisions to the external host and provides abort cleanup.

## Dependencies
Depends on platform devices, OF properties, SPI controller APIs, clocks named `pclk` and `ref_clk`, optional reset control named `spi`, IRQs, runtime PM, GPIO descriptors for CS, and relaxed MMIO accessors.

## Integration Points
Compatible strings include `xlnx,zynq-spi-r1p6`, `cix,sky1-spi-r1p6`, and `cdns,spi-r1p6`. It integrates with SPI core message scheduling through `transfer_one`; selected platforms can advertise 16/32-bit words while the default path is 8-bit.

## Risks
Clock polarity changes require toggling the enable register to avoid spurious clock transitions. FIFO/RX-empty status has a documented limitation that forces a fixed delay near completion. Buffer alignment checks only log and return from reader/writer, so unaligned multi-byte buffers can silently leave transfer accounting inconsistent. Target-mode FIFO flushing and interrupt masking must remain balanced.

## Test/Build Signals
Build with platform SPI, OF, clock, reset, and PM support. Runtime validation should cover host and target probe, decoded and non-decoded chip selects, CPOL/CPHA changes, 8/16/32-bit transfers where supported, mode-fault IRQs, runtime autosuspend/resume, system suspend/resume, and target abort after timeout.
