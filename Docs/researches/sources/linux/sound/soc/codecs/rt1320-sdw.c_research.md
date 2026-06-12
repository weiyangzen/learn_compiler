# Research: sources/linux/sound/soc/codecs/rt1320-sdw.c

## Purpose

`rt1320-sdw.c` is the SoundWire SDCA ASoC driver for Realtek RT1320/RT1321 devices. It combines smart-amplifier playback, AEC/feedback capture, DMIC capture, SDCA power management, multi-lane SoundWire properties, MBQ volume controls, DSP/MCU/RAE firmware loading, R0 and temperature calibration, and runtime/system PM.

## Important APIs and Data Structures

- `rt1320_blind_write[]`, `rt1320_vc_blind_write[]`, and `rt1321_blind_write[]` are version/device-specific initialization presets.
- `rt1320_reg_defaults[]` and `rt1320_mbq_defaults[]` seed the normal 8-bit and MBQ 16-bit regmaps.
- `rt1320_sdw_regmap` and `rt1320_mbq_regmap` configure standard SDW register access and SDW MBQ access separately.
- `struct rt1320_sdw_priv` stores component, two regmaps, SoundWire slave, init flags, version/device IDs, calibration values, firmware state, mixer mute state, work item, and BRA message state.
- Firmware helpers include `rt1320_data_rw()`, `rt1320_fw_param_protocol()`, `rt1320_load_mcu_patch()`, `rt1320_dspfw_load_code()`, and `rt1320_rae_load()`.
- Calibration helpers include `rt1320_calibrate()`, `rt1320_r0_load()`, `rt1320_t0_load()`, `rt1320_invrs_load()`, and `rt1320_set_advancemode()`.
- `rt1320_sdw_dai` exposes AIF1 for DP1 playback/DP4 capture and AIF2 for DP8/DP10 DMIC capture.

## Control Flow

Probe creates both MBQ and normal SoundWire regmaps, allocates state, parses device properties for temperature/R0 calibration and optional firmware name, initializes mute/brownout defaults, registers the component/DAIs, and enables runtime autosuspend. SoundWire `read_prop()` advertises multi-lane support, source ports 4/8/10, sink port 1, DP0 simple prepare state, and disables wake capability.

On SoundWire attach, `rt1320_io_init()` exits cache-only mode for both regmaps, reads version and device IDs, checks SDCA function status, applies the correct preset for RT1320 VA/VB/VC or RT1321, optionally reloads DSP firmware, detects RT1320 VB by ROM version, and marks hardware initialized. DAPM power events transition amp PDE23 and mic PDE11 between PS0 and PS3, waiting for actual power-state confirmation.

`rt1320_sdw_hw_params()` maps AIF1 playback to DP1, AIF1 capture to DP4, and AIF2 capture to DP8 plus DP10 for RT1320 or DP8 for RT1321. It adds the SoundWire slave to the stream and programs SDCA sample-frequency controls for amp or mic clock selectors. `hw_free()` removes the slave from the stream.

User controls can load DSP firmware, load RAE tuning, run R0 calibration, load R0/T0 values, toggle brown-out behavior, select RX channel posture, and adjust playback/capture FU volume or capture switches. Firmware loading uses DMI-derived filenames or `realtek,dspfw-name`, validates headers/device match, downloads sections with SoundWire BRA, then enables DSP firmware and restores RsRatio. RAE loading parses tagged XU/FUNC records and writes parameter data.

## Dependencies

This file depends on SoundWire core including MBQ/BRA helpers, runtime PM, regmap, DMI, firmware loading, ASoC controls/DAPM/DAI helpers, TLV controls, and the private definitions in `rt1320-sdw.h`. The header also reaches into the SoundWire bus internals for BRA-related declarations.

## Integration Points

- SoundWire IDs cover RT1320 class 0/class 1 and RT1321 class 1; driver name is `"rt1320-sdca"`.
- Machine drivers use `"rt1320-aif1"` for speaker playback/AEC capture and `"rt1320-aif2"` for DMIC capture.
- Firmware files are searched under `realtek/rt1320/` using DMI vendor/product/SKU naming, fixed MCU patch names, and optional `realtek,dspfw-name`.
- Device properties `realtek,temperature_l_calib`, `realtek,temperature_r_calib`, `realtek,r0_l_calib`, and `realtek,r0_r_calib` seed calibration loads in component probe.
- MBQ regmap is used for 16-bit FU volume controls while the normal regmap handles SDCA mute, power, and firmware/status registers.

## Risks

- This driver has several long firmware/calibration paths gated by DAPM bias-off and runtime PM; calling controls at the wrong power state may no-op or fail.
- Firmware naming is DMI-sensitive; missing or mismatched firmware prevents DSP/RAE update features.
- `rt1320_sdw_hw_params()` may return an error after adding a stream if the rate is unsupported, so error unwinding depends on upper layers calling `hw_free()`.
- Preset sequences and firmware writes include many fixed register addresses, delays, and version-specific branches; device ID/version detection must be correct.
- The header includes an internal SoundWire bus path, which is more fragile than public APIs.
- Calibration assumes DSP firmware readiness and valid power-state transitions; timeouts leave calibration state unset.

## Test and Build Signals

- Build coverage must include SoundWire SDCA, MBQ/BRA support, firmware loader, DMI, runtime PM, and ASoC.
- Probe tests should cover RT1320 VA/VB/VC and RT1321 ID paths, both regmap creations, and deferred attach initialization.
- Audio tests should cover AIF1 playback, AIF1 DP4 capture, AIF2 RT1320 two-port DMIC capture, AIF2 RT1321 one-port DMIC capture, and all supported rates.
- Control tests should exercise FU volumes/switches, RX channel select, brown-out, DSP FW update, RAE update, R0 calibration, R0 load, and temperature load.
- PM tests should validate cache-only/sync for both regmaps and resume after SoundWire unattach.
