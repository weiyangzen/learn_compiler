# Research: sources/linux/sound/soc/tegra/tegra210_mbdrc.c

## Purpose
This file implements the Tegra210 multi-band dynamic range compressor (MBDRC) sub-block used by the OPE driver. It is not a standalone platform driver; instead it exposes regmap initialization, component-control initialization, and runtime parameter programming helpers consumed by `tegra210_ope.c`.

## Important APIs/Data Structures
The exported entry points are `tegra210_mbdrc_regmap_init()`, `tegra210_mbdrc_component_init()`, and `tegra210_mbdrc_hw_params()`. They create the MBDRC regmap from the `"dynamic-range-compressor"` child node, add ALSA controls to the OPE component, and load biquad coefficient RAM when MBDRC is active.

`mbdrc_init_config` is the central static configuration. It contains global MBDRC mode, RMS/peak settings, frame/shift/channel fields, fast factors, and three `tegra210_mbdrc_band_params` blocks for low, mid, and high bands. Each band carries IIR stage count, attack/release constants, thresholds, ratios, makeup/init/attack/release gains, and 8 biquad stages with five coefficients each.

The control helpers map ALSA controls to the MBDRC regmap. `tegra210_mbdrc_get()`/`put()` cover scalar bitfields, enum helpers cover mode-like controls, byte controls cover per-band registers, threshold helpers pack/unpack four 8-bit thresholds per register, and biquad controls write AHUB RAM through `tegra210_mbdrc_write_ram()`.

## Control Flow
`tegra210_mbdrc_regmap_init()` is called by OPE probe after the main OPE regmap exists. It locates the DT child, maps its resource, creates a named `"mbdrc"` flat-cache regmap, and leaves it cache-only until runtime resume.

`tegra210_mbdrc_component_init()` runs during OPE component probe. It runtime-resumes the parent device, writes defaults from `mbdrc_init_config` into global and band registers, writes default biquad RAM for all three bands, drops the runtime PM reference, then adds the MBDRC controls to the already-registered OPE component.

`tegra210_mbdrc_hw_params()` checks the current MBDRC mode. If the block remains in bypass it returns without RAM writes; otherwise it reloads low/mid/high band biquad coefficient RAM before the stream starts.

## Dependencies
The file depends on Linux regmap, runtime PM, DT address helpers, ALSA SoC controls/TLV, and the OPE-private `struct tegra210_ope` from `tegra210_ope.h`. Register constants and parameter structures come from `tegra210_mbdrc.h`; the `TEGRA_SOC_BYTES_EXT` helper comes from `tegra210_ope.h`.

## Integration Points
The MBDRC sub-block is integrated through the OPE component, sharing `snd_soc_component_get_drvdata()` with `struct tegra210_ope`. Its controls appear on the OPE ALSA component, while its hardware accesses go through `ope->mbdrc_regmap`. Runtime cache state is coordinated by `tegra210_ope_runtime_suspend()` and `tegra210_ope_runtime_resume()`.

## Risks
The source snapshot contains apparent compile-breaking anomalies: `tegra210_mbdrc_get()` declares `unsigned int val` twice, and `tegra210_mbdrc_controls[]` starts with a duplicated/incomplete `SOC_ENUM_EXT("MBDRC Peak RMS Mode", ...)` entry. There is also a likely logic bug in component init where the fast release factor update uses `TEGRA210_MBDRC_FAST_FACTOR_ATTACK_MASK` and attack shift instead of the release mask/shift. Threshold packing uses right shifts before masking, which is unusual for values that should be shifted into fields.

AHUB RAM programming has no busy polling in this file. The code relies on the shared AHUB clock behavior comment seen in the PEQ path, but write-side contention or sequencing errors would be hard to detect without hardware testing.

## Test/Build Signals
Static inspection suggests this file would fail a C build in its current copied form because of the duplicate local declaration and malformed control initializer. Functional test coverage should exercise OPE probe with both PEQ and MBDRC child nodes, ALSA control get/put paths for scalar, enum, threshold, and coefficient controls, and stream setup with MBDRC in bypass and non-bypass modes.
