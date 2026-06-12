# Research: sources/linux/drivers/thermal/mediatek/auxadc_thermal.c

## Purpose
`auxadc_thermal.c` implements the classic MediaTek SoC thermal controller driver that samples temperatures through AUXADC and APMIXEDSYS-controlled sensor muxing. It supports multiple SoC layouts, converts calibrated raw ADC values to millidegrees Celsius, and reports the hottest bank temperature as one thermal zone.

## Important APIs and Data Structures
`struct mtk_thermal_data` is the per-SoC descriptor: sensor counts, bank layout, register arrays, mux values, calibration version, controller offsets, and buffer control fields. `struct mtk_thermal` stores MMIO bases, clocks, calibration values, banks, lock, and raw conversion callback. `struct mtk_thermal_bank` binds a bank ID back to the controller. Main callbacks are `mtk_read_temp()`, `raw_to_mcelsius_v1/v2/v3()`, `mtk_thermal_init_bank()`, and `mtk_thermal_get_calibration_data()`.

## Control Flow
Probe maps the thermal controller, loads NVMEM calibration data or defaults, resolves AUXADC and APMIXEDSYS phandles plus physical addresses, resets the controller, enables `auxadc` and `therm` clocks, prepares analog buffer/periodic sampling state, selects the conversion function for the calibration version, initializes every bank for every controller offset, and registers thermal zone 0. Reads iterate all banks, select a bank through `PTPCORESEL` when needed, read measurement registers for each sensor in that bank, convert raw values, reject out-of-range temperatures, and return the maximum valid bank temperature.

## Dependencies
The driver depends on platform MMIO resources, OF phandles and physical address translation, NVMEM cells named `calibration-data`, clocks, optional reset control, thermal OF, hwmon helpers, mutexes, and SoC-specific register layouts.

## Integration Points
Device tree must provide the thermal node, `mediatek,auxadc`, `mediatek,apmixedsys`, clocks, and optional calibration NVMEM. Thermal policy consumes the single registered zone. The thermal controller performs AHB transactions into AUXADC/APMIXEDSYS using the physical addresses programmed by this driver.

## Risks
Calibration parsing is version-specific and falls back to defaults when cells are absent or invalid, which can hide board calibration problems. `of_iomap()` mappings for AUXADC/APMIXEDSYS are not explicitly unmapped in the shown flow. Bank switching must hold the mutex because registers are banked. Invalid early samples are returned as `THERMAL_TEMP_INVALID`, and a bank with all invalid sensors can affect max-temperature logic. Per-SoC arrays must match sensor count and bank layout exactly.

## Test and Build Signals
Build coverage comes from `CONFIG_MTK_SOC_THERMAL` and should include NVMEM, OF, clocks, reset, and thermal OF. Runtime success includes no missing AUXADC/APMIXEDSYS messages, successful clock enablement, thermal zone 0 registration, hwmon exposure, and plausible maximum temperatures. Failure signals include invalid calibration warnings, missing phandles, bad physical addresses, clock enable errors, and thermal-zone registration failures.
