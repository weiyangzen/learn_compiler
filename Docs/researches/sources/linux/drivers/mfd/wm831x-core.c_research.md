# Research: sources/linux/drivers/mfd/wm831x-core.c

## Purpose
This is the central WM831x PMIC MFD core. It validates the physical chip, exposes register helpers, defines regmap access policy, handles security-key protected writes, describes child devices/resources for WM8310/WM8311/WM8312/WM832x variants, initializes IRQ/AUXADC/OTP support, and performs suspend/shutdown behavior shared by the I2C and SPI bus wrappers.

## Important APIs/data structures
Exported symbols include `wm831x_isinkv_values`, `wm831x_reg_lock()`, `wm831x_reg_unlock()`, `wm831x_reg_read()`, `wm831x_bulk_read()`, `wm831x_reg_write()`, `wm831x_set_bits()`, `wm831x_regmap_config`, `wm831x_of_match`, and `wm831x_device_shutdown()`. `wm831x_regmap_config` uses 16-bit register and value fields with `REGCACHE_MAPLE` and callbacks for readable, writable, and volatile registers. The large `struct resource` and `struct mfd_cell` arrays describe regulators, GPIO, current sinks, RTC, touch, status, watchdog, backlight, power, clock, hwmon, and backup children with per-child register and IRQ resources.

## Control flow
Bus-specific probe code allocates `struct wm831x`, creates a regmap, copies platform data, and calls `wm831x_device_init()`. The core initializes locks, stores driver data, reads parent ID, revision, and reset ID, maps the device to a supported variant, sets GPIO count and variant flags, checks and locks the security key, runs optional `pre_init`, applies platform GPIO defaults, initializes IRQs, initializes AUXADC, and then registers the variant-specific MFD children. It conditionally registers touch children for WM8311/WM8312, conditionally registers RTC only when the 32.768 kHz crystal is enabled, optionally registers backlight, initializes OTP/randomness, and runs optional `post_init`. Error paths remove MFD children and exit IRQ setup. Suspend acknowledges masked charger IRQs on wake-capable variants, and shutdown optionally clears `WM831X_CHIP_ON` for platform-requested soft shutdown.

## Dependencies
The core depends on Linux MFD, regmap, platform data, OF match tables, mutexes, and WM831x register/IRQ/regulator/pdata headers. It calls into sibling files for `wm831x_irq_init()`, `wm831x_irq_exit()`, `wm831x_auxadc_init()`, and `wm831x_otp_init()`. Register access assumes a bus-specific regmap has already been initialized by the I2C or SPI wrapper.

## Integration points
This file is the integration hub for all WM831x subdrivers. MFD cells named `wm831x-buckv`, `wm831x-buckp`, `wm831x-boostp`, `wm831x-ldo`, `wm831x-aldo`, `wm831x-gpio`, `wm831x-power`, `wm831x-rtc`, `wm831x-touch`, and others are matched by platform child drivers. `wm831x_of_match` is used by both I2C and SPI front ends. The exported register helpers are used throughout WM831x children to preserve locking and security-key policy.

## Risks
Variant tables encode hardware topology; a wrong child list or resource range can instantiate invalid regulators or omit a needed child. Security-key state is mirrored in software, so callers that bypass exported write helpers or mishandle lock/unlock ordering can desynchronize protection expectations. `wm831x_device_init()` has several nonfatal paths, such as backlight add failure and ignored OTP init return, which preserve boot but may hide partial functionality. RTC availability depends on a hardware clock bit at probe time and is not dynamically revisited. Register access allowlists must stay synchronized with silicon and child driver needs.

## Test/build signals
Build coverage requires both the core and at least one bus front end. Runtime probe should log the expected WM831x/WM832x revision, create the appropriate child platform devices, install IRQ handling, and avoid `Failed to add children`, security-key, or ID mismatch errors. Suspend testing should verify charger IRQ acknowledgement does not cause immediate wake loops. Shutdown testing should verify soft-shutdown platforms clear `WM831X_CHIP_ON` only when requested.
