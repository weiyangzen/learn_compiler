# Research: sources/linux/drivers/thermal/qcom/tsens-8960.c

## Purpose
`tsens-8960.c` provides platform data and legacy operations for early Qualcomm TSENS hardware used by MSM8960/APQ8064-style devices. It defines register fields, calibration from QFPROM, enable/disable sequencing, and suspend/resume state handling for the shared TSENS core.

## Important APIs and Data Structures
`tsens_msm8960_slope[]` supplies per-sensor slopes. `calibrate_8960()` reads `calib` or `calib_backup` QFPROM data and calls `compute_intercept_slope()`. `enable_8960()`, `disable_8960()`, `suspend_8960()`, and `resume_8960()` implement version-specific hardware control. `tsens_8960_regfields[]`, `ops_8960`, `tsens_8960_feat`, and exported `data_8960` are consumed by the shared TSENS driver.

## Control Flow
The shared core initializes from `data_8960`, allocates regmap fields using this file's register layout, calls calibration, and uses common temperature reads. Enabling a sensor reads the control register, applies a hardware-bug workaround by enabling sensors 6 through 10 together when needed, asserts software reset, sets measurement period, sleep clock, sensor bits, and TSENS enable. Suspend saves threshold/control registers and disables clocks/enables; resume resets, restores configuration and saved registers.

## Dependencies
This file depends on the shared `tsens.h` API, regmap, QFPROM helper `qfprom_read()`, thermal common operations, and the qcom TSENS composite build.

## Integration Points
`data_8960` is linked into `qcom_tsens.o` and selected by the shared TSENS OF match table. The shared core uses the register field table for threshold and status access, while this file handles legacy control quirks.

## Risks
The hardware bug around sensors above 5 requires group enablement; changing this can produce undefined readings. The comment notes 8660 has more sensors than fully handled in some field definitions. Calibration depends on QFPROM byte layout and slope compensation. Suspend/resume must preserve threshold/control state exactly.

## Test and Build Signals
Build coverage comes from `CONFIG_QCOM_TSENS` compiling the composite object. Runtime success includes successful QFPROM calibration, enabled sensors, valid common temperature reads, and preserved thresholds across suspend/resume. Failure signals include missing `calib` and `calib_backup` cells, regmap read/write errors, and invalid readings after partial sensor enablement.
