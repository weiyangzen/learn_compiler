# Research: sources/linux/sound/soc/sunxi/sun4i-i2s.c

## Purpose

This file implements the Allwinner Sunxi I2S/TDM CPU DAI driver for several controller generations. It configures audio format, clock dividers, channel maps, DMA request handling, runtime PM, regmap caching, reset control, and SoC-specific register layouts for A10 through H6/R329-style hardware.

## Important APIs/data structures

- `struct sun4i_i2s_quirks` captures per-SoC behavior: reset requirement, supported PCM formats, TX FIFO offset, regmap config, regmap fields, input/output pin counts, divider tables, clock parent callbacks, sample width callbacks, channel configuration callback, and format callback.
- `struct sun4i_i2s` stores clocks, regmap, reset, current DAI format, MCLK frequency, TDM slot settings, playback/capture DMA data, regmap fields, and variant quirks.
- Divider tables `sun4i_i2s_bclk_div`, `sun4i_i2s_mclk_div`, and `sun8i_i2s_clk_div` map integer dividers to hardware bitfield values.
- DAI operations are provided by `sun4i_i2s_dai_ops`: probe, startup format constraint, `hw_params`, `set_fmt`, `set_sysclk`, `set_tdm_slot`, and `trigger`.
- Regmap configs `sun4i_i2s_regmap_config`, `sun8i_i2s_regmap_config`, and `sun50i_h6_i2s_regmap_config` define generation-specific register defaults and cache behavior.
- Variant tables cover `sun4i_a10`, `sun6i_a31`, `sun8i_a83t`, `sun8i_h3`, `sun50i_a64_codec`, `sun50i_h6`, and `sun50i_r329`.

## Control flow

Probe allocates state, maps MMIO, obtains IRQ, selects variant quirks from OF match data, gets `apb` and `mod` clocks, initializes regmap, gets/deasserts reset when required, fills TX/RX DMA FIFO addresses, enables runtime PM, initializes regmap fields, registers DMA engine PCM, and registers the component/DAI.

Runtime resume enables the bus clock, exits regmap cache-only mode, syncs cached registers, globally enables the I2S block and first SDO line, then enables the module clock. Runtime suspend disables the module clock, SDO lines, global block, marks regmap cache-only, and disables the bus clock.

DAI startup constrains formats to the variant mask. `set_sysclk` records requested MCLK frequency. `set_tdm_slot` stores slot count and slot width, rejecting more than eight slots. `set_fmt` dispatches to the variant format function, which programs protocol, polarity, frame offset, and master/slave clock provider bits. `hw_params` computes slots/slot width, programs channel maps and slot counts, selects FIFO packing mode, chooses DMA bus width from physical sample width, writes sample resolution and word-select fields, and configures module, MCLK, and BCLK dividers. `trigger` flushes counters and enables/disables RX/TX blocks plus DMA request bits.

## Dependencies

The driver depends on ALSA SoC and DMA engine PCM APIs, common clock framework, regmap MMIO/fields, reset controller, OF matching, runtime PM, and platform-device infrastructure.

## Integration points

- OF compatibles include `allwinner,sun4i-a10-i2s`, `sun6i-a31-i2s`, `sun8i-a83t-i2s`, `sun8i-h3-i2s`, `sun50i-a64-codec-i2s`, `sun50i-h6-i2s`, and `sun50i-r329-i2s`.
- Required clocks are `apb` and `mod`; reset is required for most non-A10 variants.
- ALSA machine drivers configure the DAI through `set_fmt`, `set_sysclk`, `set_tdm_slot`, and PCM `hw_params`.
- DMA integration uses the variant TX FIFO offset and the common RX FIFO offset.

## Risks

- Clocking depends on a valid `mclk_freq` set by machine drivers before `hw_params`; unsupported oversampling or divider combinations return `-EINVAL`.
- Channel mapping differs significantly between generations, especially H6/R329 with wider channel map registers and multiple DIN pins.
- `set_tdm_slot` stores masks only indirectly by slot count/width; mask-specific routing is not implemented here.
- Runtime PM controls both clocks and regcache state; register writes while suspended would be cached and must sync correctly on resume.
- The format mask macro contains a duplicate `SNDRV_PCM_FMTBIT_S20_LE`, which is harmless but signals that supported-format changes should be reviewed carefully.

## Test/build signals

Build should succeed with `CONFIG_SND_SUN4I_I2S`, DMA engine PCM, and MMIO regmap support. Runtime validation should cover each compatible's probe, reset deassert/assert, runtime suspend/resume, I2S/left/right/DSP formats where supported, 44.1 kHz and 48 kHz clock families, 16-bit and 32-bit physical sample widths, TDM slot settings up to eight slots, and DMA playback/capture start/stop without stale DRQ bits.
