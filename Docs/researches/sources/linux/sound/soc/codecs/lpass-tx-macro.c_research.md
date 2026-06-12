# Research: sources/linux/sound/soc/codecs/lpass-tx-macro.c

## Purpose
`lpass-tx-macro.c` implements the Qualcomm LPASS TX macro ASoC codec component. It exposes three capture DAIs backed by up to eight TX decimators, provides DAPM routing for DMIC/SoundWire microphone inputs, manages TX macro clocks and register cache synchronization, and handles LPASS-version-specific microphone mux widgets for v9, v9.2, v10, and v11 style hardware.

## Important APIs/Data Structures
The central state is `struct tx_macro`, which stores the device, regmap, LPASS version data, active channel masks/counts per DAI, one active decimator per DAI, decimator mode settings, BCS state, clocks (`macro`, `dcodec`, `mclk`, optional `npl`, `fsgen`), power-domain state, and delayed work used for mute and HPF corner restoration. `struct tx_macro_data` carries per-compatible flags, version, and extra DAPM widgets/routes.

Important driver APIs include `tx_macro_hw_params()`, `tx_macro_get_channel_map()`, and `tx_macro_digital_mute()` through `tx_macro_dai_ops`; `tx_macro_enable_dec()` and `tx_macro_mclk_event()` as DAPM event handlers; `tx_macro_put_dec_enum()` for DMIC/SWR mux programming; and `tx_macro_register_mclk_output()` for publishing the SoundWire clock gate. Regmap policy is defined by `tx_regmap_config`, `tx_is_rw_register()`, and `tx_is_volatile_register()`.

The user-visible controls include per-decimator digital volumes, per-decimator ADC mode enums, AIF capture mixers that map DEC0-DEC7 to the three capture DAIs, and a `DEC0_BCS Switch`. DAPM widgets include `TX_AIF{1,2,3} CAP`, `TX DECn MUX`, `TX DMIC MUXn`, base DMIC inputs, `TX_MCLK`, `TX_SWR_CLK`, plus version-specific `TX SMIC MUXn` widgets and SWR input pins.

## Control Flow
Probe allocates `struct tx_macro`, reads match data, acquires clocks and LPASS power domains, maps MMIO, optionally adjusts SC7280 defaults, creates the regmap, initializes active decimator slots to `-1`, sets MCLK/NPL rates, enables clocks, resets and ungates the SoundWire block when requested by match flags, registers the ASoC component/DAIs, enables runtime PM, and registers an output clock named `lpass-tx-mclk`.

Component probe extends the base DAPM graph with version-specific widgets/routes, initializes the component regmap, sets up delayed work for all eight decimators, stores the component pointer, programs TX0 secondary control defaults, and enables default SWR AMIC clocks.

During routing, capture mixer controls update `active_ch_mask`, `active_ch_cnt`, and `active_decimator`. Mux controls select MSM DMIC, SWR mic, or ANC feedback sources and set `CDC_TXn_ADC_DMIC_SEL_MASK` differently for LPASS <= v9.0 and >= v9.2. `hw_params()` translates sample rates to TX path PCM-rate fields for each active decimator. `get_channel_map()` reports active capture slots to the CPU DAI.

`tx_macro_enable_dec()` sequences decimator power. On power-up it programs SWR DMIC clock selection, writes ADC mode, mutes the PGA, enables the TX clock, temporarily forces HPF cutoff to 150 Hz when needed, schedules delayed unmute and HPF restoration work, reapplies gain, and optionally enables BCS. On power-down it cancels work, restores HPF state if necessary, disables the TX clock and ADC mode, clears mute, and tears down BCS bits.

Runtime suspend puts the regmap in cache-only mode and disables `fsgen`, `npl`, and `mclk`; resume reenables them and syncs the cache.

## Dependencies
This file depends on Linux platform, clock, regmap, runtime PM, and module infrastructure, plus ALSA SoC core, DAPM, and TLV helpers. It includes `lpass-macro-common.h` for LPASS codec version constants, flags, and power-domain helpers such as `lpass_macro_pds_init()`/`lpass_macro_pds_exit()`. Device-tree compatibles supply `struct tx_macro_data` through `device_get_match_data()`.

Hardware dependencies include TX macro register layout, decimator path registers, SoundWire mic clock registers, and LPASS clock names `macro`, `dcodec`, `mclk`, optional `npl`, and `fsgen`.

## Integration Points
The registered component is named `TX-MACRO`, with DAIs `tx_macro_tx1`, `tx_macro_tx2`, and `tx_macro_tx3`. Machine drivers use the DAPM endpoints and ALSA controls to choose decimators and microphone inputs, while CPU DAI code uses `get_channel_map()` to map active TX slots.

The output clock provider supplies a gated clock derived from `npl` when present, otherwise `mclk`; its gate operations enable MCLK and the TX SoundWire clock. LPASS version match data chooses either v9 SMIC routes or v9.2-style SWR input routes, so adding a new compatible requires selecting the correct route model and clock/reset flags.

## Risks
The driver mutates the static `tx_defaults` table for SC7280 before regmap initialization, so care is needed if multiple instances with different defaults ever coexist. Clock handling calls `clk_set_rate(tx->npl, ...)` and enables/disables `tx->npl` even though it is only acquired when the match data advertises NPL, relying on optional-clock/null behavior.

Delayed work touches component registers after DAPM events; missed cancellation or stale component state could corrupt HPF/mute state. Active decimator tracking allows only one active decimator per DAI through `active_decimator`, even though the channel mask can contain multiple bits, so mixer semantics and channel-map assumptions must stay aligned. The version-specific SWR mux tables include compatibility comments for SC7280/SC8280XP that intentionally keep older routing despite newer hardware revisions.

## Test/Build Signals
Build coverage should compile the codec driver with ASoC, regmap, PM runtime, and clock-provider support. Useful runtime signals are successful binding for the listed compatibles, creation of `TX-MACRO` controls and DAIs, successful MCLK output registration, correct DAPM route creation for the selected LPASS version, valid sample-rate programming for 8 kHz through 192 kHz capture, expected channel maps after enabling DEC mixers, and clean runtime suspend/resume with regcache sync. Audio validation should exercise DMIC and SWR mic paths, delayed unmute/HPF restoration, digital mute, and BCS enable/disable.
