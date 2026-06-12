# Research: sources/linux/sound/soc/codecs/lpass-wsa-macro.c

## Purpose
`lpass-wsa-macro.c` implements the Qualcomm LPASS WSA macro ASoC codec component for speaker playback, echo capture, and voltage/current feedback capture. It manages two speaker interpolator chains, primary and mix playback DAIs, VI feedback and echo DAIs, speaker boost, compander, softclip, HD2, version-dependent mux layouts, SoundWire/MCLK clocking, and the exported speaker-mode programming API declared in `lpass-wsa-macro.h`.

## Important APIs/Data Structures
`struct wsa_macro` is the main state container. It tracks component device state, compander and EC-HQ switches, primary interpolator users, MCLK users, shared LPASS codec version, version-specific `struct wsa_reg_layout`, active DAI channel masks/counts, RX port mux selections, ear speaker gain, speaker mode, VI PCM rate, softclip state and clock users, regmap, and clocks.

`struct wsa_reg_layout` abstracts register layout differences between codec v2.1-era and v2.5+ hardware: mux field masks, compander1 offset, and softclip register base/offset. `wsa_codec_v2_1` and `wsa_codec_v2_5` select those details after reading the shared codec version.

Important APIs include `wsa_macro_set_spkr_mode()` as an exported symbol, DAI callbacks `wsa_macro_hw_params()` and `wsa_macro_get_channel_map()`, DAPM event handlers such as `wsa_macro_enable_interpolator()`, `wsa_macro_spk_boost_event()`, `wsa_macro_enable_vi_feedback()`, `wsa_macro_enable_echo()`, and controls for RX muxes, VI feedback mixers, softclip, compander, EC-HQ, and ear speaker PA gain. Regmap policy is version-aware through `wsa_is_rw_register()`, `wsa_is_readable_register()`, and `wsa_is_volatile_register()`.

The DAIs are `wsa_macro_rx1` for primary playback, `wsa_macro_rx_mix` for mix playback, `wsa_macro_vifeedback` for VI capture, and `wsa_macro_echo` for echo capture.

## Control Flow
Probe reads match flags, allocates state, acquires clocks (`macro`, `dcodec`, `mclk`, optional `npl`, `fsgen`), maps MMIO, reads the shared LPASS codec version with `lpass_macro_get_codec_version()`, chooses the v2.1 or v2.5 register layout and combines base plus version-specific reg defaults, initializes regmap, sets MCLK/NPL rates, enables clocks, resets and ungates the WSA SoundWire block, registers the component/DAIs, enables runtime PM, and registers a gated output clock.

Component probe initializes the component regmap, sets a default speaker gain offset, programs speaker rate bits for both RX paths, applies `WSA_MACRO_SPKR_MODE_1`, and then adds the v2.1 or v2.5 DAPM mux widgets that match the selected codec version.

Playback `hw_params()` calls `wsa_macro_set_interpolator_rate()`. That function first tries the mix-rate table for mix paths and then the primary-rate table, programming active interpolator registers by walking RX mux selections. Channel-map reporting derives RX slots for playback from active RX mux selections, TX slots for VI feedback from active VI mixer bits, and echo slots from RX mix echo mux fields.

RX mux controls update `rx_port_value`, `active_ch_mask`, and `active_ch_cnt` for AIF1 or mix playback. VI feedback mixer controls maintain the capture active mask for speaker protection TX paths. DAPM events for VI feedback convert the VI PCM rate to hardware fields and enable or disable speaker-protection TX paths.

Interpolator DAPM events reset and enable primary interpolator resources, DSMDEM clocks, HD2, compander, softclip, half-dB gain offset, and ear speaker gain. Speaker boost DAPM events enable smart boost and boost-path clocks before playback and disable them after power-down. Echo DAPM events enable high-quality EC clocks and force 48 kHz EC reference setup when the corresponding EC-HQ switch is enabled.

Runtime suspend marks regmap cache-only and disables `fsgen`, `npl`, and `mclk`; resume reenables them and syncs regcache.

## Dependencies
This file depends on Linux cleanup, platform, clock, OF, runtime PM, regmap, and ALSA SoC/DAPM/TLV APIs. It includes `lpass-macro-common.h` for LPASS codec version and macro flags, and includes `lpass-wsa-macro.h` for the speaker-mode enum/API. It relies on another macro driver, normally VA, to set the global LPASS codec version before WSA probe uses `lpass_macro_get_codec_version()`.

Hardware dependencies include WSA RX path, mix path, speaker protection TX path, compander, boost, softclip, echo-reference, spline-ASRC, and SoundWire clock/reset registers. Device-tree compatible data indicates whether an NPL clock is present.

## Integration Points
The component registers as `WSA MACRO`; machine drivers use its playback, mix playback, VI feedback, and echo DAIs plus DAPM endpoints `WSA_SPK1 OUT`, `WSA_SPK2 OUT`, `VIINPUT_WSA`, `WSA SRC0_INP`, and `WSA_TX DECn_INP`. The output clock provider exposes a gated clock named by `clock-output-names` or `mclk`, with gate operations that also manage WSA SoundWire clocking.

`wsa_macro_set_spkr_mode()` is exported for other codec or machine-driver code. It stores the selected mode and directly changes compander and boost settings; the header documents `WSA_MACRO_SPKR_MODE_1` as a 12 dB compander / 5.5 V smartboost profile, while the default path restores different compander and boost values.

The WSA driver is tightly coupled to shared LPASS codec version selection. Version determines register defaults, register readability/writeability, mux text widths, DAPM widget variants, compander offsets, and softclip offsets.

## Risks
Probe depends on the shared LPASS codec version already being known; if WSA probes before the version-setting macro or on unsupported hardware, it returns `-EINVAL`. The driver calls `clk_set_rate()` and enable/disable helpers on `npl` even though the clock is only acquired when match flags request it, relying on null-safe clock behavior.

Several counters are manually maintained by ALSA controls and DAPM events: RX active counts, VI active counts, primary interpolator users, MCLK users, and softclip clock users. Duplicate or unbalanced control transitions could desynchronize masks and counts. `wsa_macro_enable_softclip_clk()` decrements without an explicit lower-bound guard. `wsa_macro_enable_echo()` subtracts one from mux-derived values; an unexpected zero selection during an enable event would produce an invalid EC index.

Version-specific register offsets and masks are central to correctness. Adding new codec versions requires updating defaults, register access policy, mux enums/widgets, and layout fields together.

## Test/Build Signals
Build signals include successful compilation with ASoC, regmap, clock-provider, PM runtime, and cleanup attribute support. Runtime validation should confirm that the shared LPASS codec version is set before WSA binding, that the correct v2.1 or v2.5 DAPM widgets are added, that `WSA MACRO` controls/DAIs appear, and that MCLK output registration succeeds. Audio tests should cover primary and mix playback at supported rates, RX mux channel maps, VI feedback at 8 kHz and 48 kHz, echo capture with and without EC-HQ, speaker boost sequencing, compander and softclip switches, speaker mode changes, and runtime suspend/resume with regcache sync.
