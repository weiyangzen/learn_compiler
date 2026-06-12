# Research: sources/linux/drivers/clk/qcom/lpassaudiocc-sc7280.c

## Purpose
Implements the SC7280 LPASS audio-side clocking as two related drivers: one for the audio CC block and one for the AON CC block. It also registers a small reset controller for SoundWire audio clocks and supports a reduced QCM6490 reset-only mode.

## Important APIs/data structures
- `lpass_cc_sc7280_clocks[]`, `lpass_aon_cc_sc7280_clocks[]`, and `lpass_audio_cc_sc7280_clocks[]` describe three different exported clock sets: a small pil-mode CC set, an AON CC set, and a full audio CC set.
- `lpass_aon_cc_lpass_audio_hm_gdsc` and `lpass_aon_cc_sc7280_gdscs[]` provide the LPASS audio HM power domain.
- `lpass_audio_cc_sc7280_resets[]` and `lpass_audio_cc_reset_sc7280_desc` expose reset lines for SoundWire RX, TX, and WSA clocks.
- `lpass_audio_setup_runtime_pm()` centralizes autosuspended runtime-PM and `"iface"` PM clock acquisition.
- The file programs two different PLLs: `clk_zonda_pll_configure()` for the audio CC PLL and `clk_lucid_pll_configure()` for the AON CC PLL.

## Control flow
The file is split between static clock/GDSC/reset tables and two probe paths. `lpass_audio_cc_sc7280_probe()` handles either a QCM6490 reset-only registration through `qcom_cc_probe_by_index()` or the full SC7280 audio-CC path: runtime-PM setup, regmap mapping, Zonda PLL configuration, a couple of direct PLL register writes, `qcom_cc_really_probe()`, and then a second `qcom_cc_probe_by_index()` call to register resets from another resource index. `lpass_aon_cc_sc7280_probe()` also sets up runtime PM, then either uses `qcom_cc_probe()` in adsp-pil mode for the small CC table or maps/configures/registers the full AON CC block with its Lucid PLL and GDSC.

## Dependencies
- Qualcomm clock framework support for Zonda and Lucid PLLs, branches, RCGs, dividers, muxes, GDSCs, resets, and common registration helpers.
- Runtime PM plus PM clock helpers.
- DT bindings for LPASS audio and AON clock IDs, plus compatible-string branching for SC7280 and QCM6490.

## Integration points
- Exports multiple logical providers from one source file: audio CC clocks, AON CC clocks, pil-mode CC clocks, one GDSC, and a reset provider.
- Consumes `"iface"` PM clock and multiple parent clocks through DT-described inputs.
- Uses `qcom,adsp-pil-mode` to switch registration shape at runtime.
- Uses separate MMIO resource indices for the main clock block and the reset block.

## Risks
- This file has the most branching of the set: compatible-based mode switching, adsp-pil mode, dual platform drivers, and separate reset registration. That increases regression risk.
- It mutates a shared `regmap_config` structure before each probe, so ordering and per-driver assumptions matter.
- Direct raw register writes for PLL settings (`0x4`, `0x8`) bypass higher-level helper abstractions and must stay consistent with hardware expectations.

## Test/build signals
- Build success depends on several Qualcomm helper subsystems and SC7280/QCM6490 DT bindings.
- Runtime validation should cover all modes separately: SC7280 audio CC full probe, SC7280 AON CC full probe, adsp-pil-mode probe, and QCM6490 reset-only probe.
- Probe logs already distinguish failures to register clocks versus resets, which is useful because the audio CC path performs two registrations.
