# Research: sources/linux/sound/soc/codecs/rk3308_codec.c

## Purpose
`rk3308_codec.c` implements the ALSA SoC driver for the Rockchip RK3308 internal audio codec. It exposes the codec as a platform ASoC component with one full-duplex DAI, manages MMIO regmap access, detects supported codec revisions, configures ADC/DAC digital interfaces, publishes capture/playback controls and DAPM routes, and sequences analog bias/power around the internal microphone and headphone/lineout paths.

## Important APIs/Data Structures
`struct rk3308_codec_priv` stores device, codec and GRF regmaps, optional reset, clocks, component pointer, and detected codec version. `rk3308_codec_clocks` names required clocks `hclk`, `mclk_rx`, and `mclk_tx`. User controls cover eight microphone capture volumes/switches, HPF switches/cutoff enums, line-out volume/switch, headphone volume/switch, and HPMIX gain. DAPM data is split into large `rk3308_codec_dapm_widgets` and `rk3308_codec_dapm_routes` arrays. `rk3308_codec_dai_ops` handles `.set_fmt` and `.hw_params`; `rk3308_codec_dai_driver` exposes stereo playback and 1-8 channel capture at 8-192 kHz with S16/S20_3LE/S24/S32 formats.

## Control Flow
Platform probe allocates state, obtains the GRF syscon, optional codec reset, and three clocks, enables the clocks, reads the chip ID from GRF, rejects unsupported version B, maps MMIO, creates a 32-bit-stride regmap, applies optional microphone-bias percentage from device tree, and registers the component/DAI. Component probe stores the component pointer, toggles hardware reset, writes `RK3308_GLB_CON` into working state, initializes problematic reset defaults, and enables ADC zero-cross detection.

DAI format setup handles codec clock-provider/consumer mode, I2S, left/right-justified, and DSP_A formats, plus bit/frame clock inversion. For master mode it temporarily clears `RK3308_ADC_DIG_WORK` so all ADC groups take clock changes together, then restores it. `hw_params` dispatches playback to DAC digital configuration and capture to ADC group configuration; capture validates channel count as mono or even channels up to eight, programs format bits, normal channel selection, mono mode if needed, and enables only the used ADC groups. Bias transitions implement documented power-up and power-down sequences for DAC enable, ADC reference, and current charge.

## Dependencies
The driver depends on platform device probing, MMIO regmap, reset controls, bulk clocks, syscon/GRF access, OF properties, and ALSA SoC controls, DAPM, DAI, TLV, and PCM params APIs. It uses register definitions and bit masks from `rk3308_codec.h`.

## Integration Points
The OF match is `rockchip,rk3308-codec`, and the driver registers as platform driver `rk3308-acodec`. Device tree must provide a `rockchip,grf` phandle and usually the three named clocks; it may provide `rockchip,micbias-avdd-percent` with exact 5 percent steps from 50 percent upward within the hardware range. Machine drivers bind to DAI `rk3308-hifi` and control routing through the exposed DAPM inputs/outputs and ALSA controls.

## Risks
Version B is explicitly unsupported, so boards using that silicon fail probe. Clocks are enabled with devm helpers but there is no explicit remove path in this file to disable them after successful probe. Many regmap writes in format, params, bias, and initialization paths ignore return values. Capture channel routing assumes channels are packed by ADC left/right groups, so unusual TDM layouts need machine-driver validation. Power sequencing uses estimated sleeps, and analog behavior may be board-sensitive.

## Test/Build Signals
Build should succeed with `CONFIG_SND_SOC_RK3308` and resolve reset, clk, syscon, regmap, and ASoC symbols. Probe should log a supported codec version, not report missing GRF or clocks, and register `rk3308-hifi`. Runtime tests should exercise playback and 1/2/4/6/8-channel capture, all supported PCM formats, codec master and slave formats, HPF controls, micbias property validation, and bias off/standby transitions without pops or stuck clocks.
