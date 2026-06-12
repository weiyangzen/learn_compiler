# Research: sources/linux/drivers/hwmon/wm831x-hwmon.c

## Purpose

This platform driver exposes WM831x PMIC auxiliary ADC readings through the hwmon subsystem. It reports four generic AUX voltage channels, named supply/battery/wall voltage channels, PMIC chip temperature, and battery temperature as an ADC-derived voltage.

## Important APIs/data structures

The driver has no private data structure; it registers hwmon groups with the parent MFD `struct wm831x` as drvdata. Important callbacks are `show_voltage()`, `show_chip_temp()`, `show_label()`, and `wm831x_hwmon_probe()`. Attribute generation is handled by `WM831X_VOLTAGE` and `WM831X_NAMED_VOLTAGE` macros plus explicit `temp1` and `temp2` sensor attributes.

## Control flow

Probe retrieves the parent WM831x object using `dev_get_drvdata(pdev->dev.parent)` and calls `devm_hwmon_device_register_with_groups()` with the static attribute group. Voltage reads call `wm831x_auxadc_read_uv()` and convert microvolts to millivolts. Chip temperature reads call `wm831x_auxadc_read()` and apply the PMIC-specific formula `(512.18 - raw) / 1.0983`, returning millidegree Celsius. Labels are served from `input_names`.

## Dependencies

This file depends on the platform bus, hwmon grouped registration, hwmon sysfs helpers, and the WM831x MFD AUXADC API from `linux/mfd/wm831x/core.h` and `linux/mfd/wm831x/auxadc.h`.

## Integration points

It is bound as the `wm831x-hwmon` platform child of the WM831x MFD. Userspace sees a standard hwmon device named `wm831x` with `in*_input`, `in*_label`, `temp*_input`, and `temp*_label` files.

## Risks

The driver assumes the platform device parent has valid WM831x drvdata. Battery temperature is intentionally reported as voltage because the thermistor conversion depends on external board components; userspace must apply board-specific conversion. The chip temperature formula uses integer arithmetic, so changes must preserve rounding and units.

## Test/build signals

Build requires WM831x MFD support and hwmon. Runtime validation should confirm platform child creation by the MFD, successful ADC reads, correct millivolt and millidegree units, stable labels, and managed cleanup when the platform device is removed.
