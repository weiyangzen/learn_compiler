# Research: sources/linux/drivers/mmc/host/uniphier-sd.c

## Purpose

`uniphier-sd.c` is the Socionext UniPhier SD/eMMC platform glue driver built on the shared TMIO MMC core. It supplies UniPhier-specific clock, reset, DMA, UHS voltage/pinctrl/syscon, host-mode, hardware reset, and compatible-data handling while delegating generic command/IRQ/request sequencing to `tmio_mmc_core.c`.

## Important APIs and Data Structures

- `struct uniphier_sd_priv` embeds `struct tmio_mmc_data` and stores pinctrl states, clock, resets, DMA channel, DMA direction, UHS syscon regmap/channel, cached clock rate, and compatible capability flags.
- Capability flags `UNIPHIER_SD_CAP_EXTENDED_IP` and `UNIPHIER_SD_CAP_BROKEN_DMA_RX` select newer IP features and RX-DMA workaround behavior.
- Two `tmio_mmc_dma_ops` implementations exist: `uniphier_sd_external_dma_ops` for older external DMAengine use and `uniphier_sd_internal_dma_ops` for newer built-in DMA registers.
- UniPhier hooks installed into `tmio_mmc_host` include `clk_enable`, `clk_disable`, `set_clock`, optional `card_hw_reset`, optional voltage switch, and DMA ops.
- `uniphier_sd_match` maps three Socionext compatible strings to capability flags.

## Control Flow

Probe gets the IRQ, allocates private data, reads compatible flags, acquires clock and resets, initializes TMIO platform flags, allocates the TMIO host, optionally wires eMMC hardware reset, optionally initializes UHS pinctrl/syscon support and voltage-switch op, chooses internal or external DMA ops, sets bus shift and clock callbacks, enables clocks/resets, initializes UniPhier host registers, fills OCR and transfer limits, masks interrupts, requests the TMIO IRQ handler, and calls `tmio_mmc_host_probe()`.

External DMA maps the current TMIO SG list, prepares one DMAengine slave transaction on a single `rx-tx` channel, enables DMA only when issue work runs, and delays enabling `TMIO_STAT_DATAEND` until the DMA callback completes. Internal DMA supports one aligned SG segment, writes direction/width/address registers, uses fake non-NULL channel markers to signal availability, starts DMA from issue work, and unmaps in data-end handling. Both DMA paths fall back to PIO by disabling TMIO DMA enable when setup cannot proceed.

Clock enable prepares the functional clock, sets it to the maximum rate, caches the rate, sets `f_min`/`f_max`, and deasserts resets. Clock setting stops SDCLK, updates SDR/UHS syscon mode, computes UniPhier-specific divisors including 1/1 and 1/1024 extensions, writes the clock register, and restarts SDCLK. Voltage switching writes the signal-voltage register, selects default or `uhs` pin state, and toggles UHS mode in the system controller.

## Dependencies

- TMIO shared core/header and platform data flags.
- Linux clock, reset, DMAengine, DMA mapping, MMIO, bitfield, pinctrl, syscon/regmap, OF, platform device, and MMC APIs.
- Device tree properties include compatible strings, resets, optional `socionext,syscon-uhs-mode`, `uhs` pinctrl state, DMA channel `rx-tx`, and common MMC properties.

## Integration Points

- Generic request/IRQ/PIO behavior comes from `tmio_mmc_core.c`; this file registers `tmio_mmc_irq()` as the IRQ handler.
- The glue driver overrides TMIO host operations for hardware reset and signal voltage switch only when the MMC core capabilities require them.
- UHS mode is coordinated across controller register, pinctrl state, and an SoC syscon register.
- Newer UniPhier IP uses built-in DMA registers; older IP asks the DMAengine for a shared RX/TX channel.

## Risks

- Internal DMA only supports a single SG segment aligned to 8 bytes; otherwise requests silently fall back to PIO.
- Pro5 marks RX DMA broken, so fake channel markers intentionally enable TX but force RX PIO.
- External DMA deliberately delays DATAEND interrupts until DMA completion because hardware can assert DATAEND too early.
- Clock divisor logic depends on cached `clk_rate`; incorrect rate programming affects MMC timing and `f_min`.
- If UHS setup fails, UHS caps are cleared, so device-tree capability changes need runtime confirmation.

## Test and Build Signals

- Build requires TMIO core, Socionext platform support, regmap/syscon, pinctrl, clock/reset, and DMAengine APIs.
- Probe/runtime logs include DMA channel fallback warnings, UHS setup warnings, clock/reset acquisition failures, and TMIO core diagnostics.
- Tests should cover old and extended IP compatibles, broken-RX-DMA compatible, PIO fallback, external DMA read/write, internal DMA TX/RX where supported, 1.8 V and 3.3 V switching, UHS SDR50/SDR104 mode selection, eMMC hardware reset, runtime PM through TMIO helpers, and removal clock/reset cleanup.

