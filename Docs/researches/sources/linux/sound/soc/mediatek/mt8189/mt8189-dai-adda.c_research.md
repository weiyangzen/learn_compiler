# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-dai-adda.c

## Purpose

`mt8189-dai-adda.c` implements the MT8189 analog/digital audio DAI block: ADDA playback, ADDA capture through MTKAIF, AP DMIC capture, and AP DMIC channel 3/4 capture. It provides DAI driver definitions, controls, DAPM widgets/routes, rate conversions, codec-interface configuration, DMIC setup, downlink gain/SDM setup, uplink IIR setup, MTKAIF phase-delay setup, and PMIC VS1 voter handling.

## Important APIs/Data Structures

- `struct mtk_afe_adda_priv` stores per-ADDA downlink and uplink rates.
- ADDA rate enums encode hardware selectors for DL and UL sample-rate fields; `adda_dl_rate_transform()` and `adda_ul_rate_transform()` translate PCM rates to those selectors.
- `mtk_adda_controls[]` exposes `ADDA_DL_GAIN`, `MTKAIF_DMIC Switch`, and `ADDA_DL_MAX_VOL Switch`.
- Mixer controls `mtk_adda_dl_ch1_mix[]` through `mtk_adda_dl_ch4_mix[]` connect many DL, ADDA UL, gain, PCM, and SRC sources into ADDA playback channels.
- `mtk_dai_adda_widgets[]` defines playback/capture mixers, clock-gate supplies, source-enable supplies, MTKAIF/pad-top supplies, AP DMIC supplies, FIFO reset supplies, VS1 voter supplies, and ADDA UL muxes.
- `mtk_dai_adda_routes[]` connects memifs and sources into ADDA playback and capture paths, including MTKAIF and AP DMIC mux choices.
- `mtk_dai_adda_driver[]` registers four DAIs: `ADDA`, `ADDA_CH34`, `AP_DMIC`, and `AP_DMIC_CH34`.
- `mt8189_dai_adda_register()` is the exported registration hook used by the AFE PCM platform driver.

## Control Flow

Registration allocates an `mtk_base_afe_dai`, fills its DAI driver, control, widget, and route arrays, initializes per-DAI private data, and appends it to `afe->sub_dais`. `init_adda_priv_data()` allocates private state for `ADDA` and `ADDA_CH34`, then aliases `AP_DMIC` to the ADDA state and `AP_DMIC_CH34` to the ADDA_CH34 state.

During `hw_params`, `mtk_dai_adda_hw_params()` validates the DAI ID and dispatches by stream direction. Playback goes through `set_playback_hw_params()`: it stores the DL rate, programs DL source rate/output mode/mute/gain/voice-mode fields, clears predistortion, writes DL source control registers for `ADDA`, sets SDM gain, chooses 2nd-order SDM, and enables SDM auto reset. Capture goes through `set_capture_hw_params()`: it stores UL rate, derives voice mode, enables IIR, writes 35 Hz high-pass IIR coefficients for ADDA or DMIC source blocks, selects AMIC mode for MTKAIF ADDA capture, and enables DMIC-specific source fields for AP DMIC paths.

DAPM events handle power sequencing. `mtk_adda_ul_event()` can switch MTKAIF RX data mode to DMIC and program DMIC settings before power-up, then delays and clears DMIC flags after power-down. `mtk_adda_pad_top_event()` programs pad-top configuration based on MTKAIF protocol. `mtk_adda_mtkaif_cfg_event()` programs MTKAIF protocol 2 variants, optional clock inversion, and MISO phase-delay alignment using phase data from `mt8189_afe_private`. `mtk_adda_dl_event()` delays after playback power-down. VS1 voter events update ADDA DL/UL active flags and call `mt6363_vs1_vote()`, which toggles PMIC voter registers when DL-at-max-volume or UL activity requires the rail.

## Dependencies

This file uses Linux regmap and delay helpers, ASoC control/DAPM macros, and local MT8189 AFE clock/common/interconnection headers. It depends on `mt8189_afe_private` fields such as `dai_priv`, `mtkaif_dmic`, `mtkaif_protocol`, `mtkaif_chosen_phase`, `mtkaif_phase_cycle`, `pmic_regmap`, `is_adda_dl_on`, `is_adda_ul_on`, and `is_adda_dl_max_vol`.

## Integration Points

`mt8189_afe_pcm_dev_probe()` calls `mt8189_dai_adda_register()` before combining sub-DAIs. The resulting CPU DAIs are referenced by machine-driver backend links `AP_DMIC_BE` and `AP_DMIC_CH34_BE`; the `ADDA` DAI can be routed by DAPM to headset codecs through frontend DL memifs. The interconnection bit definitions in `mt8189-interconnection.h` are used directly in mixer controls to connect memifs and internal producers into ADDA DL channels. PMIC integration is indirect through `afe_priv->pmic_regmap`.

## Risks

- AP DMIC private data is shared with ADDA private data, so state fields such as `ul_rate` can be overwritten by another path using the same shared block.
- The downlink playback setup programs ADDA DL source registers only for `MT8189_DAI_ADDA`; `ADDA_CH34` accepts playback ops but skips the main register writes in that branch.
- Several mixer entries are manually mapped; any wrong interconnection bit silently routes a channel incorrectly.
- MTKAIF phase-delay code assumes phase arrays are initialized correctly and uses widget names to distinguish ADDA versus ADDA6 behavior.
- VS1 voter writes are skipped if `pmic_regmap` is absent; boards needing the voter must ensure that regmap is populated elsewhere.
- Rate transforms warn and fall back to 48 kHz selectors rather than returning errors for unsupported rates.

## Test/Build Signals

Build signals are successful compilation with the MT8189 AFE common headers and no unresolved `mt8189_dai_adda_register()` reference from the PCM platform driver. Runtime checks should include ADDA playback, MTKAIF capture, AP DMIC capture, AP DMIC CH34 capture, DAPM route switching through `ADDA_UL_Mux`, `MTKAIF_DMIC Switch`, and `ADDA_DL_MAX_VOL Switch`. Dmesg should show no invalid-rate warnings, no DAPM event failures, and no PMIC regmap errors when VS1 voter paths are active.
