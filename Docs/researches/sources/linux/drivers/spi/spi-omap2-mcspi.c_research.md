# Research: sources/linux/drivers/spi/spi-omap2-mcspi.c

## Purpose

This file implements the TI OMAP2/OMAP4/AM654 McSPI controller driver. It supports host and target modes, multiple chip-select channels, PIO and DMA transfers, runtime PM context restore, FIFO configuration, 3-wire operation, and per-message handling of single-channel versus multi-channel controller modes.

## Important APIs/data structures

- `struct omap2_mcspi` stores controller state: MMIO base/physical address, DMA channels, runtime PM context, optional reference clock, FIFO state, target-abort state, pin direction, max transfer length, and multi-mode chip-select bookkeeping.
- `struct omap2_mcspi_dma` stores per-chip-select TX/RX DMA channels and completions.
- `struct omap2_mcspi_cs` stores per-device channel base/physical address, word length, cached mode, list node, and shadow channel registers.
- `omap2_mcspi_setup_transfer()` programs word length, clock divisors, pin direction, 3-wire direction, chip-select polarity, and SPI mode.
- `omap2_mcspi_txrx_pio()` and `omap2_mcspi_txrx_dma()` implement transfer data paths.
- `omap2_mcspi_prepare_message()` decides whether multi-mode can be used and normalizes FORCE bits.
- PM callbacks save/restore controller and channel context.

## Control flow

Probe chooses host or target allocation based on the `"spi-slave"` property, configures SPI controller callbacks and mode/bits masks, reads OF/platform configuration, maps registers with optional SoC offset, allocates one DMA channel pair per chip select, requests the shared IRQ, gets an optional reference clock, enables runtime PM, initializes the controller, and registers it.

Per-device setup allocates `omap2_mcspi_cs`, records per-channel register addresses, links the state into the context-save list, resumes runtime PM, and runs default transfer setup. Message preparation determines whether all transfers are exactly one word and have compatible `cs_change` behavior; if so, multi-mode can be used, otherwise single-channel FORCE-bit handling is used.

`transfer_one()` disables the channel, optionally asserts GPIO-backed chip select through the FORCE bit path, reconfigures transfer-specific speed/word length or 3-wire direction, selects RX-only/TX-only/full-duplex mode, enables FIFO for DMA-mapped transfers, enables the channel, seeds dummy TX data for RX-only transfers, and calls DMA or PIO. It then disables the channel, clears FIFO mode, and restores default configuration if overridden.

DMA uses slave SG descriptors, per-CS completions, explicit DMA request bits in CHCONF, RX transfer-length reduction workarounds, and manual reads of trailing RX words when needed. PIO loops poll TXS/RXS/EOT bits for 8/16/32-bit words and handles turbo-mode RX-only final words.

## Dependencies

The driver depends on SPI core internals, platform data, OF matching, DMA engine, pinctrl, runtime PM, clocks, completions, MMIO, and per-SoC configuration data. It expects DMA channel names `rxN`/`txN` for each chip select when DMA is available.

## Integration points

The controller exposes setup, cleanup, set_cs, prepare_message, can_dma, transfer_one, target_abort, and optional max_transfer_size callbacks to the SPI core. OF compatibles `"ti,omap2-mcspi"`, `"ti,omap4-mcspi"`, and `"ti,am654-mcspi"` select register offset and max-transfer behavior. Runtime PM integrates with autosuspend and context restore. System suspend/resume calls SPI controller suspend/resume plus runtime force suspend/resume.

## Risks

DMA RX has hardware-specific transfer-reduction and manual-tail handling, making length, FIFO, and turbo-mode interactions high risk. The FORCE-bit chip-select model must stay synchronized with GPIO chip-select use and multi-mode decisions. Target-mode abort must complete all waiters to avoid hangs. Runtime resume restores cached channel registers, so any path that changes hardware without updating shadows can break resume behavior. Several timeout paths log errors but continue with partial counts converted to `-EIO` by callers.

## Test/build signals

Build signals include `module_platform_driver(omap2_mcspi_driver)`, OF device-table metadata, platform alias, and module metadata. Runtime signals include DMA request failures and `-EPROBE_DEFER`, IRQ request failure, clock acquisition fallback to `OMAP2_MCSPI_MAX_FREQ`, timeout logs for TXS/RXS/EOT/EOW, controller registration status, and PM callback warnings for pinctrl/controller suspend/resume failures.
