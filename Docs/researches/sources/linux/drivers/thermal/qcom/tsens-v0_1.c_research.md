# Research: sources/linux/drivers/thermal/qcom/tsens-v0_1.c

## Purpose
`tsens-v0_1.c` supplies platform data, calibration formats, and init quirks for Qualcomm TSENS v0.1 families such as 8226, 8909, 8916, 8939, 8974, and 9607.

## Important APIs and Data Structures
Legacy calibration layout descriptors include `tsens_8916_nvmem`, `tsens_8974_nvmem`, and `tsens_8974_backup_nvmem`. Calibration helpers are `calibrate_8916()`, `calibrate_8974_nvmem()`, and `calibrate_8974()`. Init helpers set SoC-specific slopes and offsets before `init_common()`. `tsens_v0_1_regfields[]`, `tsens_v0_1_feat`, and multiple `struct tsens_plat_data data_*` objects describe each supported SoC.

## Control Flow
The shared TSENS core selects one `data_*` object, calls its init function to program common state and set slopes/offsets, then calls its calibration function. Calibration first tries newer NVMEM cell parsing where implemented, then falls back to legacy QFPROM reads, extracts p1/p2 points, applies required fixups, and calls `compute_intercept_slope()`. Temperature reads use `get_temp_common()`.

## Dependencies
The file depends on `tsens.h`, bitfield helpers, NVMEM consumer APIs, QFPROM legacy reads, and the shared TSENS core's calibration/read helpers.

## Integration Points
Each exported `data_*` object is linked into `qcom_tsens.o` and selected by the shared TSENS OF match table. Hardware IDs arrays remap logical sensors to TSENS hardware indices for SoCs with gaps.

## Risks
Calibration fallback paths support both new NVMEM cells and legacy packed QFPROM formats; mismatched layouts will skew all temperatures. `fixup_8974_points()` deliberately adds bits rather than ORing for one-point calibration. Per-SoC slope and offset constants are hard-coded. Register fields assume no critical interrupt support on v0.1 hardware.

## Test and Build Signals
Build coverage requires `CONFIG_QCOM_TSENS`. Runtime success includes successful calibration from either NVMEM or legacy QFPROM, correct sensor count/hardware ID mapping, and plausible temperatures from `get_temp_common()`. Failure signals include missing calibration cells, warnings to migrate 8974 calibration data, and bad temperatures from incorrect slope/fixup data.
