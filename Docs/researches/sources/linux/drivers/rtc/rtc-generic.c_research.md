# Research: sources/linux/drivers/rtc/rtc-generic.c

## Purpose
This file implements a minimal platform driver that registers an RTC using class operations supplied as platform data. It is an adapter for platforms that already provide RTC callbacks elsewhere.

## Important APIs and Data Structures
- `generic_rtc_probe()` retrieves `const struct rtc_class_ops *` from device platform data.
- `devm_rtc_device_register()` registers the RTC as `"rtc-generic"`.
- `platform_set_drvdata()` stores the resulting RTC device.

## Control Flow
The probe path gets the ops pointer, calls managed RTC registration, handles registration errors, stores driver data, and returns success. The driver is registered with `module_platform_driver_probe()`, so it is probe-only and has no remove path.

## Dependencies
The driver depends on platform device infrastructure and the Linux RTC core. It does not perform hardware access, matching beyond platform name, feature setup, IRQ handling, or nvmem registration.

## Integration Points
Board or architecture code must create a `rtc-generic` platform device and attach valid `rtc_class_ops` as platform data. All actual behavior is delegated to those callbacks.

## Risks
There is no explicit null check for platform data before passing ops to RTC registration. Feature flags and range limits are not adjusted here, so correctness depends entirely on the provider callbacks and RTC core defaults. Because it uses probe-only registration, it is not designed for dynamic unbind/rebind workflows.

## Test/Build Signals
Build with generic RTC support and instantiate a platform device carrying valid ops. Runtime validation is mostly delegated: successful registration, working callback paths, and graceful failure if callback registration returns an error.
