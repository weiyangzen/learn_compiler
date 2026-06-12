# Research: sources/linux/sound/soc/tegra/tegra210_peq.c

## Purpose
This file implements the Tegra210 parametric equalizer (PEQ) sub-block inside OPE. It provides regmap creation, default coefficient initialization, ALSA controls for PEQ activation/stage count and per-channel biquad parameters, and save/restore helpers for runtime PM.

## Important APIs/Data Structures
The exported entry points are `tegra210_peq_regmap_init()`, `tegra210_peq_component_init()`, `tegra210_peq_save()`, and `tegra210_peq_restore()`. PEQ register defaults set `TEGRA210_PEQ_CFG` and both RAM control registers.

`biquad_init_gains` and `biquad_init_shifts` contain default per-channel PEQ coefficients and shifts sized by `TEGRA210_PEQ_GAIN_PARAM_SIZE_PER_CH` and `TEGRA210_PEQ_SHIFT_PARAM_SIZE_PER_CH`. `biquad_coeff_buffer` is a temporary transfer buffer for control get/put.

The ALSA controls expose PEQ active mode, number of biquad stages, and gain/shift parameter arrays for eight channels.

## Control Flow
`tegra210_peq_regmap_init()` locates the `"equalizer"` DT child, maps its resource, creates a named `"peq"` regmap, and leaves it cache-only.

`tegra210_peq_component_init()` runtime-resumes the parent OPE device, programs default active/stage settings, writes default gain and shift RAM for all eight channels, runtime-suspends, and adds PEQ controls to the OPE component.

Control get/put for RAM uses runtime PM around sequential RAM reads/writes. Save and restore iterate all eight channels and copy RAM through the supplied arrays for OPE suspend/resume.

## Dependencies
The file depends on Linux DT address helpers, regmap, runtime PM, ALSA controls, `tegra210_ope.h` for `struct tegra210_ope` and `TEGRA_SOC_BYTES_EXT`, and `tegra210_peq.h` for register/size constants.

## Integration Points
PEQ is not registered as its own ASoC component. It attaches controls to the OPE component and uses `ope->peq_regmap`. OPE probe owns child regmap initialization, and OPE runtime PM owns PEQ save/restore sequencing.

## Risks
`biquad_coeff_buffer` is a single static buffer shared by all controls, so concurrent control accesses could race. `tegra210_peq_save()` and `tegra210_peq_restore()` iterate all channels but always read/write into the same supplied gain/shift arrays, so only one channel's values can be retained by the current OPE buffers. RAM access assumes sequential operations do not require per-read busy polling.

## Test/Build Signals
This file is expected to build only with OPE because it uses `struct tegra210_ope`. Tests should cover missing `"equalizer"` child handling, PEQ control enumeration, channel-specific RAM get/put, runtime suspend/resume preservation, and coefficient/stage defaults after component probe.
