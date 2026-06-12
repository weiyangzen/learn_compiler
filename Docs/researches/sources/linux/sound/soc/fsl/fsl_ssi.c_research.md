# Research: sources/linux/sound/soc/fsl/fsl_ssi.c

## Purpose

This file implements the Freescale SSI ALSA SoC CPU DAI driver for MPC8610 and i.MX SSI blocks. It supports I2S, left-justified, DSP_A/B, AC97, synchronous/asynchronous operation, DMA or FIQ PCM backends, single/dual/dynamic FIFO modes, clock generation, TDM masks, debug interrupt counting, system sleep PM, and legacy machine-device registration.

## Important APIs/Data Structures

- `struct fsl_ssi_soc_data` describes SoC behavior: i.MX vs PowerPC style, i.MX21 register limitations, offline configuration limitations, and SISR write-clear masks.
- `struct fsl_ssi` holds regmap, IRQ, copied DAI driver, DAI format, active stream bits, I2S/network mode, sync mode, DMA/FIQ and FIFO mode flags, clocks, cached suspend registers, DMA params, FIQ params, legacy card device data, debug stats, watermarks, AC97 lock, and SDMA peripheral configs.
- `struct fsl_ssi_regvals` caches per-direction SIER/SRCR/STCR/SCR bits so enable/disable can avoid unsafe online reconfiguration.
- DAI ops include `startup`, `shutdown`, `hw_params`, `hw_free`, `set_fmt`, `set_tdm_slot`, and `trigger`.
- AC97 support is implemented through `fsl_ssi_ac97_read`, `fsl_ssi_ac97_write`, and `snd_ac97_bus_ops`.
- Regmap callbacks define readable, volatile, precious, and writeable register behavior.

## Control Flow

Probe reads DT mode and FIFO/DMA properties, selects AC97 or I2S DAI template, maps registers, creates the regmap, obtains IRQ, applies symmetric stream constraints for synchronous non-AC97 mode, computes FIFO watermarks and maxburst, initializes i.MX-specific clocks and PCM backend, registers AC97 ops when needed, registers the component/DAI, requests the IRQ for DMA cases, creates debugfs, initializes SSI registers, and optionally registers a legacy sound card or AC97 codec platform device.

Startup enables the IPG clock and applies even period-size constraints for dual/dynamic FIFO modes. `set_fmt` programs SCR/STCR/SRCR for audio format, clock polarity, provider/consumer role, I2S/network mode, and synchronous behavior. `set_tdm_slot` validates slot width/count, programs DC fields and slot masks while temporarily enabling SSIEN. `hw_params` sets BCLK in master mode, enables baudclk, programs word length, adjusts I2S/network mode for 16-bit or mono cases, and updates dynamic FIFO SDMA config. `trigger` calls enable/disable helpers, with special AC97 slot setup before TX start. Sleep suspend caches SFCSR/SACNT and enables regcache-only; resume restores watermarks and AC97 control before syncing regcache.

## Dependencies

The file depends on regmap, common clock, platform/OF APIs, interrupts, DMA/FIQ i.MX PCM helpers, SDMA peripheral config, ALSA SoC, ALSA AC97, and debug helpers declared in `fsl_ssi.h`. It includes `imx-pcm.h` for `imx_pcm_dma_init`, `imx_pcm_fiq_init`, and FIQ parameter types.

## Integration Points

Device tree compatible strings select MPC8610, i.MX21, i.MX35, or i.MX51 behavior. DT properties influence AC97 mode (`fsl,mode = "ac97-slave"`), synchronous mode (`fsl,ssi-asynchronous` absent), DMA vs FIQ (`fsl,fiq-stream-filter`), FIFO depth, and SDMA script type from `dmas`. Machine drivers use standard DAI ops, while older bindings are supported by registering a platform device derived from root compatible or AC97 codec name. Debugfs integration comes from `fsl_ssi_dbg.c`.

## Risks

Older SoCs cannot safely reconfigure key bits while SSI is enabled, so `offline_config` sequencing is essential. AC97 has documented hardware limitations around slot filtering and repeated register reads; the driver uses fixed delays rather than polling. BCLK generation must satisfy the IPG/5 limit and depends on baud clock availability. Dual/dynamic FIFO modes require even period sizes and SDMA script support to avoid channel swap or neglected FIFO1 data. Shared TX/RX bits make disable sequencing risky when both streams are active. The global `fsl_ac97_data` means AC97 register ops assume a single active SSI AC97 instance.

## Test/Build Signals

Build validation requires ASoC SSI, regmap, clocks, i.MX PCM DMA/FIQ, AC97 if enabled, and debugfs optional support. Runtime tests should cover playback/capture in I2S master and slave modes, TDM masks, synchronous/asynchronous mode, mono and 16-bit special cases, dual/dynamic FIFO DMA, FIQ stream filtering, AC97 register read/write and 48 kHz capture, suspend/resume, and debugfs stat increments. Warning/error signals include missing baud clock in master mode, `bitclk > ipgclk / 5`, failed sysclk divisor search, TX FIFO fill timeout, invalid slot widths, and IRQ overrun/underrun counters.
