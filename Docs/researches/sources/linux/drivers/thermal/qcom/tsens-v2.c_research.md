# Research: sources/linux/drivers/thermal/qcom/tsens-v2.c

## Purpose
`tsens-v2.c` supplies register fields, feature data, calibration programming, and no-RPM initialization for Qualcomm TSENS v2.x and related IPQ variants. It supports critical interrupts, wider sensor sets, direct temperature result format, and conversion-register calibration.

## Important APIs and Data Structures
Feature descriptors are `tsens_v2_feat`, `ipq8074_feat`, and `ipq5332_feat`. `tsens_v2_regfields[]` covers SROT version/control, measure period, threshold/status/clear/mask fields, critical interrupt fields, watchdog/CC monitor fields, and per-sensor valid/temperature fields. `tsens_v2_calibration()` reads NVMEM cells `mode`, `base0`, `base1`, and per-sensor offsets, then `tsens_v2_calibrate_sensor()` writes conversion registers. `init_tsens_v2_no_rpm()` directly resets, configures period/result format, enables sensors, and enables TSENS.

## Control Flow
Generic v2 platform data uses `init_common()`, common valid-bit temperature reads, and common resume. IPQ no-RPM platform data uses `init_tsens_v2_no_rpm()` and v2 calibration. Calibration reads mode/base cells, iterates sensors, reads `tsens_sens<id>_off`, computes slope/czero values for two-point or one-point modes, and writes each sensor's conversion register.

## Dependencies
The file depends on `tsens.h`, NVMEM consumer APIs, regmap and regmap fields, bitfield helpers, and the shared TSENS core.

## Integration Points
`data_tsens_v2`, `data_ipq8074`, `data_ipq5332`, `data_ipq5424`, and backward-compatible `data_8996` are linked into `qcom_tsens.o` and selected by the shared TSENS OF match table. The shared core uses the regfield table for thermal zones, interrupts, watchdog bits, and valid temperature reads.

## Risks
The v2 calibration math divides by `base1 - base0`; invalid calibration cells can break conversion programming. Per-sensor offset cell names must match hardware IDs, not logical indices. No-RPM init writes measurement period and result format directly, so feature selection must match hardware. Trip ranges differ for IPQ variants, with 0 to 204 C limits rather than the generic -40 to 120 C range.

## Test and Build Signals
Build coverage requires `CONFIG_QCOM_TSENS`. Runtime success includes successful NVMEM calibration on IPQ no-RPM variants, enabled sensors with temperature-format results, valid-bit reads, critical interrupt support where enabled, and resume via common helpers. Failure signals include missing `mode`, `base0`, `base1`, or per-sensor offset cells, regmap field allocation failures, and invalid sensor counts above `MAX_SENSORS`.
