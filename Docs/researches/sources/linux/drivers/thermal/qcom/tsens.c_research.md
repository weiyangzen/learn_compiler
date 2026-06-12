# Research: sources/linux/drivers/thermal/qcom/tsens.c

## Purpose
Implements the common Qualcomm TSENS thermal sensor platform driver. It reads calibration from nvmem, maps TSENS register fields through regmap, converts TSENS hardware values to milli-Celsius, registers per-sensor thermal zones, handles threshold interrupts, exposes debugfs diagnostics, and delegates SoC-specific setup to `struct tsens_ops` from sibling TSENS version files.

## Important APIs/data structures
- `struct tsens_irq_data` captures threshold status, programmed threshold values, interrupt masks, and clear bits for lower, upper, and critical interrupt sources.
- Calibration helpers: `qfprom_read()`, `tsens_read_calibration()`, `tsens_calibrate_nvmem()`, `tsens_calibrate_common()`, `tsens_read_calibration_legacy()`, and `compute_intercept_slope()`.
- Conversion helpers: `degc_to_code()`, `code_to_degc()`, `tsens_hw_to_mC()`, and `tsens_mC_to_hw()`.
- Thermal ops: `tsens_get_temp()` and `tsens_set_trips()` behind `tsens_of_ops`.
- Common initialization and registration: `init_common()`, `tsens_register()`, `tsens_probe()`, `tsens_remove()`.
- IRQ paths: `tsens_irq_thread()`, `tsens_critical_irq_thread()`, `tsens_combined_irq_thread()`, `tsens_register_irq()`.

## Control flow
- `tsens_probe()` selects `struct tsens_plat_data` from the OF compatible table, optionally overrides sensor count from `#qcom,sensors`, allocates a variable-length `struct tsens_priv`, assigns hardware IDs, validates mandatory ops, runs SoC-specific init/calibration, and then registers all thermal zones.
- `init_common()` locates the platform device for the node, maps split or legacy TSENS register spaces, initializes regmaps, allocates `regmap_field` handles according to the `regfield_ids` layout, validates TSENS enable state, configures watchdog fields for v2.3+ hardware, initializes the upper/lower lock, and enables interrupts for v0.1+.
- Calibration reads per-sensor point data and base values from nvmem or legacy packed blobs, falls back to default points in calibrationless mode, applies calibration offset workarounds for selected modes, and computes per-sensor slope/offset curves.
- Temperature reads go through the SoC-provided `get_temp` callback, usually `get_temp_tsens_valid()` or `get_temp_common()`, which poll validity/ready bits and convert ADC code or deci-Celsius fields to milli-Celsius.
- `set_trips()` clamps thermal-framework low/high thresholds to hardware-supported ranges, converts them to hardware units, programs threshold fields under `ul_lock`, clears and enables lower/upper interrupts.
- IRQ handlers scan registered sensors, detect violated thresholds, update thermal zones for lower/upper trips, and mask Linux-unused critical interrupts after observing critical/watchdog events.
- Suspend/resume dispatch through optional SoC ops; common resume re-enables v2+ watchdog and interrupt state after memory suspend.

## Dependencies
- Local TSENS declarations and platform data in `tsens.h` plus sibling implementation files such as `tsens-v0_1.c`, `tsens-v1.c`, `tsens-v2.c`, and `tsens-8960.c`.
- Linux thermal framework, including OF thermal-zone registration and optional hwmon sysfs.
- nvmem cells for calibration data and optional legacy qfprom blobs.
- regmap/regmap-field, syscon for older shared GCC register layouts, platform resources, OF matching, debugfs, and PM/suspend infrastructure.

## Integration points
- Matches many `qcom,*-tsens` compatibles and registers platform driver `qcom-tsens`.
- Exposes each TSENS sensor as a thermal zone with `get_temp` and `set_trips`.
- Exports common helpers used by TSENS version-specific source files.
- Supports old DTs with combined SROT/TM register blocks and newer DTs with split resources.
- Creates debugfs entries under `tsens/<device>/version` and `tsens/<device>/sensors` when debugfs is enabled.

## Risks
- `init_common()` depends on the exact ordering of `enum regfield_ids`; reordered enum values would break the allocation loops.
- Calibration parsing is sensitive to nvmem cell names, packed legacy formats, calibration mode semantics, and per-platform offsets.
- Hardware versions differ sharply: pre-v0.1 hardware has shared interrupt/threshold registers, v2 has masks and critical interrupts, and v2.3+ adds watchdog fields.
- Trip programming clamps values silently to feature limits, which can hide overly broad or invalid thermal policy input.
- Some old DTs lack IRQ resources, so systems may rely on polling behavior or partial interrupt support.

## Test/build signals
- Build is driven by the Qualcomm thermal Kconfig/Makefile outside this file and requires the sibling TSENS platform data objects that provide `data_*` symbols.
- Probe failures log invalid sensor counts, init failure, and calibration failure via `dev_err_probe()`.
- Runtime signals include thermal-zone registration presence, hwmon sysfs creation, threshold IRQ activity, debugfs sensor slope/offset output, and watchdog debug messages on v2.3+ hardware.
- Useful validation paths are OF thermal registration, nvmem calibration read success, interrupt registration for `uplow`/`critical` or `combined`, suspend-to-RAM followed by threshold operation, and temperature reads through each enabled sensor.
