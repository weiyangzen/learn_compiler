# Research: sources/linux/drivers/spi/spi-rzv2m-csi.c

## Purpose

This file implements the Renesas RZ/V2M Clocked Serial Interface as a SPI controller. It supports host and target allocation, PIO-only FIFO transfers, 8-bit and 16-bit words, optional SS-pin handling in target mode, interrupt-driven receive readiness, and target abort notification.

## Important APIs and Data Structures

- `struct rzv2m_csi_priv` stores MMIO base, CSI and peripheral clocks, controller, active TX/RX buffers, transfer counters, bytes per word, wait queue, status/error flags, target abort state, and SS-pin policy.
- Register helpers update bitfields in `CSI_MODE`, `CSI_CLKSEL`, `CSI_CNT`, `CSI_INT`, FIFO windows, and trigger-level registers.
- Controller callbacks are `setup`, `transfer_one`, and `target_abort`.

## Control Flow

Probe chooses target or host allocation from `spi-slave`, decides whether the SS pin is used for target mode, maps registers, gets IRQ and clocks, gets the shared reset, initializes the wait queue, fills SPI controller capabilities, requests the IRQ, deasserts reset, puts the block into software reset, enables `csiclk`, and registers the controller.

Setup programs SPI mode, bit order, host/target role, SS polarity, performs a software reset pulse, and briefly starts/stops operation to settle clock polarity. Each transfer stores buffers and length, configures RX-only versus send/receive mode, updates host clock divisor, and runs `rzv2m_csi_pio_transfer()`. The PIO loop computes chunk size based on FIFO capacity and word size, fills TX FIFO if needed, starts the engine, waits for RX trigger or errors, stops host operation, drains or copies RX FIFO, and repeats.

## Dependencies

The driver depends on platform devices, OF properties, reset control, clocks, SPI core APIs, interrupts, wait queues, polling helpers, log2 helpers, and MMIO accessors.

## Integration Points

The compatible string is `"renesas,rzv2m-csi"`. The optional `spi-slave` property selects target mode; `renesas,csi-no-ss` disables target SS-pin use. The controller advertises CPOL/CPHA, LSB-first, CS-high, GPIO descriptors, and 8/16-bit word support.

## Risks

There is no DMA path, so long transfers are chunked through PIO and wait queues. Target-mode waits are interruptible and report `-EINTR` on abort, while host-mode waits time out after one second. FIFO level checks are strict and return `-EIO` if hardware levels differ from expected chunk sizes. Clock setup clamps requested host speed to 8 MHz and may change `csiclk` rate to satisfy the PCLK/2 restriction.

## Test and Build Signals

The file registers `rzv2m_csi` via `module_platform_driver()`. Probe validates IRQ, clocks, reset, software reset completion, clock enable, and controller registration. Runtime diagnostics include underrun, overflow, TX timeout, and RX timeout error reporting from transfer completion.
