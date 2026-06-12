# Research: sources/linux/sound/soc/codecs/lpass-va-macro.c

## Purpose
`lpass-va-macro.c` implements the Qualcomm LPASS VA macro ASoC codec component for voice-assist capture paths. It exposes three capture DAIs, routes up to four VA decimators from local DMIC or SoundWire microphone inputs, manages VA DMIC clock dividers and FS generation, discovers or assigns LPASS codec version information, and registers an `fsgen` clock output.

## Important APIs/Data Structures
The primary state is `struct va_macro`, which tracks active channel masks/counts per DAI, the configured DMIC clock divider, whether the block has a SoundWire master or NPL clock, decimator modes, regmap, clocks, power-domain state, and per-DMIC-pair clock use counts/dividers. `struct va_macro_data` provides SoC-specific booleans for SoundWire master and NPL clock support plus an optional fixed codec version.

Important APIs are `va_macro_hw_params()`, `va_macro_get_channel_map()`, and `va_macro_digital_mute()` via `va_macro_dai_ops`; `va_macro_enable_dec()` for decimator DAPM sequencing; `va_macro_enable_dmic()`/`va_dmic_clk_enable()` for DMIC clock management; `va_macro_validate_dmic_sample_rate()` for device-tree rate validation; `va_macro_set_lpass_codec_version()` for register-based version discovery; and `va_macro_register_fsgen_output()` for publishing the FS generator clock. Regmap access is constrained by `va_regmap_config`, `va_is_rw_register()`, `va_is_readable_register()`, and `va_is_volatile_register()`.

Controls include per-decimator volumes and ADC mode enums. DAPM widgets include `VA_AIF{1,2,3} CAP`, AIF capture mixers, four `VA DECn MUX` decimator muxes, four DMIC muxes, eight local `VA DMICn` ADC widgets, SWR input pins, a `vdd-micb` regulator supply, and the `VA_MCLK` supply.

## Control Flow
Probe allocates state, acquires optional `macro`/`dcodec`, required `mclk`, optional `npl`, and LPASS power domains, reads `qcom,dmic-sample-rate`, validates it into one of the supported MCLK divider values, maps MMIO, initializes regmap, applies match-data feature flags, sets MCLK/NPL rates, enables clocks, sets the global LPASS codec version from match data or VA core ID registers, initializes SoundWire mic clock defaults and reset/clock bits when the VA block is a SoundWire master, registers the component/DAIs, enables runtime PM, registers the `fsgen` output clock, and stores a clock handle for DAPM use.

DAPM mux controls update ADC-vs-DMIC selection bits when a non-zero DMIC source is selected. Capture mixer controls update active decimator masks/counts per DAI. `hw_params()` maps capture rates to TX path PCM-rate fields for active decimators. `digital_mute()` toggles the PGA mute bit on every active decimator for the DAI.

DMIC widgets call `va_dmic_clk_enable()`, which groups DMICs in pairs, reference-counts each pair clock, applies the configured divider on first enable, handles frequency-change signaling when a lower divider is needed while users remain active, and disables the pair clock when the count reaches zero. Decimator DAPM events program ADC mode, enable TX path clock, gate and ungate HPF zero detection around cutoff changes, force HPF cutoff to 150 Hz during startup when needed, reapply gain, and disable TX clock on power-down.

The exported `fsgen` clock uses `fsgen_gate_ops`: prepare optionally enables MCLK for SoundWire-master variants, requests MCLK/FS broadcast through VA registers, and turns on VA SoundWire clocking; unprepare reverses those steps. Runtime PM cache-only suspend disables NPL and MCLK, while resume reenables them and syncs regcache.

## Dependencies
The file depends on Linux bitfield, clock, platform, runtime PM, regmap, regulator, and OF helpers, and ALSA SoC/DAPM/TLV APIs. It includes `lpass-macro-common.h` for LPASS codec version helpers and power-domain setup. Device tree must provide compatible match data and, for normal operation, `qcom,dmic-sample-rate`; missing DMIC rate falls back to DIV2 with an error log.

The driver expects clock names `macro`, `dcodec`, `mclk`, optional `npl`, and a generated `fsgen` output. It also relies on VA core ID registers to distinguish supported codec versions when match data does not provide a fixed version.

## Integration Points
The component registers as `VA MACRO` with DAIs `va_macro_tx1`, `va_macro_tx2`, and `va_macro_tx3`. Machine drivers interact through DAPM routes, DMIC/SWR mux controls, decimator mode controls, and channel maps returned to the CPU DAI. The driver sets the shared LPASS codec version through `lpass_macro_set_codec_version()`, which is consumed by other macro drivers such as WSA.

The `fsgen` clock provider exposes a clock named from `clock-output-names` or `fsgen`, allowing other audio blocks to request FS generation. SoundWire-master variants also program VA SWR clock/reset registers and default SWR mic dividers.

## Risks
`va_macro_tx_mixer_put()` increments or decrements channel counts without checking for duplicate enables or disables, so repeated control operations could desynchronize counts from the bitmask if the ALSA control path does not suppress no-op transitions. DMIC clock reference counts are signed and are decremented on disable; unexpected unbalanced DAPM events could underflow counters and leave registers inconsistent.

Probe treats invalid `qcom,dmic-sample-rate` as fatal but a missing property as DIV2 fallback, which is intentional but easy to misinterpret. Version discovery rejects instances that do not report `CORE_ID_1_HAS_VAMACRO` and rejects unknown major/minor combinations, so new hardware needs explicit version handling. Clock handling differs between SoundWire-master and non-master variants, making new match data sensitive to the `has_swr_master` and `has_npl_clk` flags.

## Test/Build Signals
Build signals are successful compilation with ASoC, regmap, regulator, OF, and clock-provider support. Runtime validation should confirm binding for all listed compatibles, correct `qcom,dmic-sample-rate` parsing, successful codec version selection, creation of `VA MACRO` controls and DAIs, FS generator clock registration, and clean runtime suspend/resume. Audio tests should cover VA DMIC and SWR input routes, all four decimators, sample-rate programming from 8 kHz to 192 kHz, digital mute, channel-map reporting, and DMIC pair clock reference behavior.
