# Research: sources/linux/sound/soc/samsung/i2s.c

## Purpose
This file implements the Samsung I2S ASoC CPU DAI driver. It supports primary and optional secondary playback DAIs, capture on the primary DAI, variant-specific register layouts, runtime PM, dmaengine registration, optional internal DMA, and optional clock-provider registration for CDCLK/RCLK/prescaler clocks.

## Important APIs/data structures
`struct samsung_i2s_variant_regs` describes bit offsets/masks for each hardware generation. `struct samsung_i2s_dai_data` stores quirks, rates, variant registers, and optional fixups. `struct i2s_dai` tracks per-DAI state, DMA data, requested RFS/BFS, and primary/secondary pairing. `struct samsung_i2s_priv` stores shared device state, locks, clocks, suspend register cache, variant data, and clock-provider data. DAI ops include sysclk, format, hw_params, startup/shutdown, trigger, clkdiv, delay, probe, and remove.

## Control flow
Probe selects variant data from OF or platform ID, allocates one or two DAIs, maps registers, enables `iis`, fills primary DMA addresses, registers dmaengine PCM, creates/registers a secondary platform device when required, registers the component, enables runtime PM, registers clocks if `#clock-cells` exists, and stores the parent op clock. Startup marks a DAI opened and elects a manager. Format/sysclk/clkdiv calls validate against active paired DAIs. `hw_params` sets channel count, data length, DMA width, and frame rate. Trigger configures clocks/dividers, applies variant fixups, starts/stops TX/RX DMA bits, and flushes FIFOs on stop. Runtime PM saves/restores selected registers and gates clocks.

## Dependencies
Dependencies include ASoC, DT bindings, platform data, dmaengine helper, IDMA export, clocks/clock-provider APIs, runtime PM, MMIO I/O, and register definitions in `i2s-regs.h`.

## Integration points
OF compatibles cover S3C6410, S5PV210, Exynos5420, Exynos7, Exynos7 I2S1, and Tesla FSD. Machine drivers refer to `samsung-i2s`, `samsung-i2s-sec`, `samsung-i2s.0`, and secondary platform names.

## Risks
Primary/secondary arbitration is lock-sensitive; changing clocks or format while the paired DAI is active returns `-EAGAIN`. Secondary device lifecycle is delicate. The optional IDMA path depends on `samsung,idma-addr`. Clock-provider registration manually creates mux/divider/gate clocks and must unwind correctly. Runtime PM save/restore covers only selected registers, so new register use must be audited for suspend behavior.

## Test/build signals
Build with `CONFIG_SND_SAMSUNG_I2S` and OF variants enabled. Runtime signals include successful component registration, valid primary and secondary playback/capture, correct RCLK/BCLK rates, no "Other DAI busy" unless expected, functioning runtime suspend/resume, and IDMA registration when the quirk and address are present.
