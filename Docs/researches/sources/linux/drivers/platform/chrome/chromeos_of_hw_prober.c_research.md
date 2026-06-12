# Research: sources/linux/drivers/platform/chrome/chromeos_of_hw_prober.c

## Purpose
This file implements a ChromeOS device-tree hardware prober for systems with multiple possible I2C component variants. It probes platform-specific touchscreen and trackpad options and lets the matching component be enabled.

## Important APIs/Data Structures
`struct hw_prober_entry` maps a machine compatible string to a prober callback and data. `struct chromeos_i2c_probe_data` wraps `i2c_of_probe_cfg` and simple probe options. The `hw_prober_platforms[]` table describes Hana, Spherion, Squirtle, Steelix, and Voltorb probing actions.

## Control Flow
Module init first checks whether the current machine matches any prober entry. If it does, it registers a platform driver and a synthetic platform device. Probe walks the prober table and invokes matching prober callbacks. `-EPROBE_DEFER` aborts and defers; other unrecoverable errors are ignored so later probers can still run.

## Dependencies
The file depends on OF, I2C, `i2c-of-prober`, platform devices, and dynamic OF support selected by Kconfig. It imports the `I2C_OF_PROBER` namespace.

## Integration Points
It integrates with board device trees through `of_machine_is_compatible()` and with I2C component probing through `i2c_of_probe_component()`. It supplies regulator, reset-GPIO, compatible, and delay options for specific component variants.

## Risks
The prober table must be kept synchronized with board compatible strings and hardware options. Ignoring non-defer errors improves resilience but can hide failed probes. Timing options are hardware-specific and comments indicate some regulators are assumed always-on.

## Test/Build Signals
Build is controlled by `CONFIG_CHROMEOS_OF_HW_PROBER`. Runtime tests need matching OF machine compatibles and alternate I2C components. `-EPROBE_DEFER` behavior and successful synthetic platform-device registration are important signals.
