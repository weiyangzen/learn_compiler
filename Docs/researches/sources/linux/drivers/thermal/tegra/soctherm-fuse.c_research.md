# Research: sources/linux/drivers/thermal/tegra/soctherm-fuse.c

## Purpose
This file calculates Tegra SOCTHERM calibration register values from SoC fuse fields. It converts shared chip calibration fuses and per-sensor fuse readings into the `THERMA`/`THERMB` values written into each TSENSOR `SENSOR_CONFIG2` register.

## Important APIs and Data Structures
The exported internal APIs are `tegra_calc_shared_calib()` and `tegra_calc_tsensor_calib()`, declared in `soctherm.h`. They operate on `struct tegra_soctherm_fuse`, `struct tsensor_shared_calib`, and `struct tegra_tsensor`. `div64_s64_precise()` provides fixed-point rounding for the calibration math.

## Control Flow
`tegra_calc_shared_calib()` reads the SoC common fuse register, extracts base CP/FT and shifted CP/FT fields with the SoC masks, optionally reads the spare realignment register for pre-Tegra210 layouts, sign-extends shift fields, and computes actual CP/FT calibration temperatures. `tegra_calc_tsensor_calib()` reads each sensor fuse, derives actual sensor CP/FT counts, computes sensor slope and intercept, applies per-sensor alpha/beta correction factors, and packs the final signed calibration fields into a 32-bit register value.

## Dependencies
The file depends on the Tegra fuse API `tegra_fuse_readl()`, SoC-specific masks and nominal factory temperatures supplied by descriptor files, and register-field definitions from `soctherm.h`.

## Integration Points
`soctherm.c` calls the shared calibration routine once during probe and the per-sensor routine for every entry in the selected `tegra_soctherm_soc`. The produced `tegra->calib[]` values are written by `enable_tsensor()` before the hardware temperature conversion is enabled.

## Risks
Fuse bit layouts differ by SoC family, and incorrect masks or spare-realignment handling will produce systematic temperature errors. The code uses fixed-point signed arithmetic and sign extension; errors here can be hard to detect without calibrated hardware. A suspicious point is that `shifted_cp` is assigned from the masked field but then sign-extended from `val`, so changes around this path need careful validation against actual fuse layouts.

## Test and Build Signals
Build coverage requires Tegra fuse support and the SOCTHERM composite object. Runtime signals include successful fuse reads during probe, plausible `Therm_A/B` values in SOCTHERM debugfs, stable thermal-zone temperatures across sensors, and correct operation on Tegra114/124/132/210 fuse layouts.
