# Research: sources/linux/drivers/hwmon/wm8350-hwmon.c

## Purpose

This platform driver exposes WM8350 PMIC auxiliary ADC voltage inputs through hwmon. It reports USB, battery, and line voltage readings with labels.

## Important APIs/data structures

The file has no driver-private state. It uses the platform device's drvdata as `struct wm8350`. Important callbacks are `show_voltage()`, `show_label()`, and `wm8350_hwmon_probe()`. The `WM8350_NAMED_VOLTAGE` macro defines paired input and label attributes for three channels.

## Control flow

Probe obtains the WM8350 MFD pointer with `platform_get_drvdata(pdev)` and registers a managed hwmon device named `wm8350`. Reads call `wm8350_read_auxadc(wm8350, channel, 0, 0)`, multiply by `WM8350_AUX_COEFF`, convert to millivolts, and print through the sysfs callback. Labels are selected from the static channel-name table.

## Dependencies

The driver depends on the platform bus, hwmon grouped registration, hwmon sysfs helpers, and WM8350 MFD/comparator headers. It relies on the parent MFD to instantiate the platform device and provide valid drvdata.

## Integration points

It binds to the `wm8350-hwmon` platform alias and exposes `in0`, `in1`, and `in2` hwmon voltage channels. The integration is intentionally thin: all hardware access is delegated to the WM8350 MFD AUXADC function.

## Risks

There is no explicit error handling around `wm8350_read_auxadc()` in the read path, so behavior depends on that helper's return semantics. Unit conversion must remain aligned with the WM8350 auxiliary ADC coefficient. Because labels are indexed by channel constants, mismatched enum values in the MFD headers would produce incorrect labels.

## Test/build signals

Build requires WM8350 MFD support and hwmon. Runtime checks should confirm platform binding, the presence of three input/label pairs, plausible millivolt values, and managed hwmon cleanup on device removal.
