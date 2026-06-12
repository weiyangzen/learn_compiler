# Research: sources/linux/drivers/thermal/qcom/tsens-v1.c

## Purpose
`tsens-v1.c` provides platform data and register definitions for Qualcomm TSENS v1.x and v1 no-RPM variants. It supports common v1 calibration, QCS404 legacy fallback, and a no-RPM init path that directly enables sensors.

## Important APIs and Data Structures
`tsens_qcs404_nvmem` describes a legacy calibration layout. `calibrate_v1()` tries common calibration first, then reads packed `calib` data and computes slopes/intercepts. `init_8956()` supplies MSM8956 slopes. `init_tsens_v1_no_rpm()` resets and enables sensors without RPM firmware. `tsens_v1_regfields[]`, `tsens_v1_feat`, `tsens_v1_no_rpm_feat`, and `data_tsens_v1`, `data_8937`, `data_8956`, `data_8976`, and `data_ipq5018` are consumed by the TSENS core.

## Control Flow
The shared core selects platform data, initializes register fields, runs the selected init callback, calibrates if provided, and uses `get_temp_tsens_valid()` for reads. The no-RPM init path calls `init_common()`, asserts software reset, builds a sensor-enable mask from hardware IDs, enables TSENS, and deasserts reset.

## Dependencies
This file depends on the shared TSENS core, regmap/regmap fields, bit operations, delays/slab helpers, and legacy QFPROM calibration access.

## Integration Points
The v1 platform data is part of the `qcom_tsens` composite object. Shared interrupt and thermal-zone handling use the field table for thresholds, status, valid bits, and upper/lower interrupt status.

## Risks
No-RPM variants rely on direct register control; using the wrong feature data can leave sensors disabled. Calibration fallback only handles the QCS404-style packed format in `calibrate_v1()`. The register field table has no critical interrupt support, matching v1 hardware assumptions. Hard-coded slopes for 8956 must match sensor ordering.

## Test and Build Signals
Build coverage comes from `CONFIG_QCOM_TSENS`. Runtime success includes valid-bit temperature reads, sensor enable masks matching hardware IDs, and calibration from common or fallback data. Failure signals include `Init common failed`, `Reset failed`, `Sensor Enable failed`, `Enable failed`, and QFPROM read errors.
