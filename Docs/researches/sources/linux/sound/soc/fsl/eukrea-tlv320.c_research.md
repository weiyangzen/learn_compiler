# Research: sources/linux/sound/soc/fsl/eukrea-tlv320.c

## Purpose
This file implements an i.MX machine driver for Eukrea CPUIMX boards using a TLV320AIC23 codec connected to an SSI interface in I2S mode. It supports both device-tree configuration and older non-DT machine detection paths.

## Important APIs and Data Structures
`eukrea_tlv320_hw_params()` configures the codec clock to `CODEC_CLOCK` 12 MHz, sets a two-slot SSI TDM mask, and attempts to configure the CPU DAI system clock as `IMX_SSP_SYS_CLK` input.

`eukrea_tlv320_dai` is the single DAI link. It uses I2S, normal bit/frame polarity, codec bit/frame provider mode, and a TLV320AIC23 hifi codec DAI. `eukrea_tlv320` is the card object. `imx_tlv320_dt_ids[]` matches `eukrea,asoc-tlv320`.

## Control Flow
Probe assigns the card device. In DT mode, it parses the card name from `eukrea,model`, gets the SSI controller phandle, optionally gets the codec phandle from the SSI node, reads AUDMUX internal/external port numbers, converts hardware one-based numbering to zero-based AUDMUX API numbering, and stores OF nodes in the DAI link CPU/platform/codec components.

In non-DT mode, the driver fills hard-coded component names for `imx-ssi.0` and `tlv320aic23-codec.0-001a`, then names the card `cpuimx-audio`.

The driver configures AUDMUX differently for i.MX27/v1 AUDMUX and i.MX25/i.MX35/i.MX51/v2 AUDMUX. If no compatible AUDMUX is found and DT explicitly requested the driver, probe fails; in non-DT mode it returns success without registering a card so unrelated machines are ignored. Finally it registers the card with `devm_snd_soc_register_card()`.

## Dependencies
The driver depends on platform devices, OF parsing, I2C codec presence, ASoC, TLV320AIC23 codec definitions, i.MX SSI, i.MX AUDMUX helpers, and legacy `machine_is_eukrea_*` checks. Kconfig selects TLV320AIC23 I2C, AUDMUX, FSL SSI, and i.MX PCM DMA.

## Integration Points
It registers as platform driver `eukrea_tlv320` with OF compatible `eukrea,asoc-tlv320` and module alias `platform:eukrea_tlv320`. It binds CPU/platform DAI components either by OF node or by legacy names. AUDMUX configuration is a board-level integration point that routes SSI signals to external pins/codecs.

## Risks
The codec phandle is read from the SSI node as `codec-handle`, so DT binding mistakes can leave the codec component unset. AUDMUX port numbers are adjusted from one-based DT/hardware numbering to zero-based API numbering, which is easy to misconfigure. `snd_soc_dai_set_tdm_slot()` return value is ignored. The CPU sysclk operation may return `-EINVAL` because `fsl_ssi` lacks `set_sysclk`; that case is intentionally tolerated.

## Test and Build Signals
Build requires `SND_SOC_EUKREA_TLV320` and selected i.MX SSI/AUDMUX/PCM/TLV320 dependencies. Runtime validation includes successful DT property parsing or legacy machine detection, AUDMUX v1/v2 configuration, card registration, codec sysclk setup during `hw_params`, and playback/capture using the TLV320AIC23 hifi DAI.
