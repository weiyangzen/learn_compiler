# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-dai-adda.c

## Purpose

This file implements the MT8192 ADDA, ADDA channel 3/4, and AP DMIC DAI support. It defines analog/digital audio DAPM routes, MTKAIF and DMIC setup, ADDA playback/capture hardware programming, sidetone filter controls, and DAI registration.

## Important APIs/Data Structures

The file defines DAPM mixers for ADDA playback channels, sidetone filter input mixers, supplies for ADDA AFE, playback, capture, MTKAIF configuration, AP DMIC, FIFO reset, and clock supplies. `mtk_adda_controls[]` exposes controls for sidetone gain, positive sidetone gain, ADDA downlink gain, MTKAIF DMIC mode, and ADDA6-only mode.

Key callbacks include `mtk_adda_ul_event()`, `mtk_adda_ch34_ul_event()`, `mtk_adda_pad_top_event()`, `mtk_adda_mtkaif_cfg_event()`, `mtk_adda_dl_event()`, `mtk_adda_ch34_dl_event()`, `mtk_stf_event()`, and `mtk_dai_adda_hw_params()`. The DAI driver table registers `ADDA`, `ADDA_CH34`, `AP_DMIC`, and `AP_DMIC_CH34`.

## Control Flow

Playback `hw_params` programs downlink sample-rate conversion, upsampling, mute-off bits, recommended gain, predistortion clear registers, SDM gain, 2nd-order SDM selection, and SDM auto reset for either primary ADDA or ADDA third DAC registers. Capture `hw_params` programs uplink voice mode, IIR settings and coefficients, internal ADC selection, MTKAIF receive mode, and optional DMIC source configuration.

DAPM events request GPIO pins before ADDA capture/playback and release them after a 125 us delay on power down. MTKAIF config events select protocol 1 or 2, optionally configure phase compensation for protocol 2 clock phase mode, and program delay cycles between MISO channels. Sidetone power-up selects the coefficient table by current uplink rate, writes coefficients with ready polling, and clears bypass/gain; power-down bypasses and mutes sidetone.

## Dependencies

This file depends on regmap, delays, clock names from the DAPM clock supplies, ADDA helper rate transforms from the included common ADDA header, GPIO helpers from `mt8192-afe-gpio.c`, clock helpers from `mt8192-afe-clk.c`, and interconnection constants from `mt8192-interconnection.h`.

## Integration Points

`mt8192_dai_adda_register()` adds ADDA DAIs, controls, widgets, and routes into the platform driver's sub-DAI list. It also aliases AP DMIC private data slots to the corresponding ADDA slots. The DAPM routes connect memif outputs to ADDA playback, ADDA capture to memif inputs, and sidetone output back into ADDA playback.

## Risks

MTKAIF phase configuration depends on `afe_priv->mtkaif_chosen_phase[]` and `mtkaif_phase_cycle[]`; invalid calibration state causes warnings and incomplete protocol-2 clock-phase setup. Several DAPM GPIO requests do not propagate failures. The sidetone coefficient write loop only warns on readiness timeout, so bad hardware state can degrade sidetone silently. ADDA and ADDA6 register paths are similar but separate, which raises the risk of channel 3/4 drift from channel 1/2 behavior.

## Test/Build Signals

Build should validate register fields, ADDA common helpers, and DAPM route names. Runtime tests should cover playback and capture on primary ADDA, channel 3/4 ADDA, AP DMIC variants, MTKAIF DMIC and ADDA6-only controls, sidetone enablement at 16/32/48 kHz uplink rates, and absence of GPIO, MTKAIF phase, or coefficient-ready warnings.
