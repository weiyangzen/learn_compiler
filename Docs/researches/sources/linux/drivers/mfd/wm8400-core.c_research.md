# Research: sources/linux/drivers/mfd/wm8400-core.c

## Purpose
This file is the WM8400 MFD core and I2C front end. It verifies the chip identity, initializes a regmap, registers the codec child device, runs optional platform initialization, and exposes a helper to reset the codec register cache.

## Important APIs/data structures
`wm8400_volatile()` marks interrupt/status/shutdown registers as volatile. `wm8400_register_codec()` creates one devres-managed MFD cell named `"wm8400-codec"` and passes the parent `struct wm8400` as platform data. `wm8400_init()` performs chip validation and platform setup. `wm8400_regmap_config` uses 8-bit registers, 16-bit values, `REGCACHE_MAPLE`, max register `WM8400_REGISTER_COUNT - 1`, and the volatile callback. The exported API is `wm8400_reset_codec_reg_cache()`.

## Control flow
When I2C support is enabled, `wm8400_driver_init()` registers the I2C driver at subsystem init time. Probe allocates `struct wm8400`, initializes an I2C regmap, stores device data, and calls `wm8400_init()` with platform data. Init reads `WM8400_RESET_ID` and requires `0x6172`, reads `WM8400_ID` to log chip revision, registers the codec child, then calls `pdata->platform_init()` if supplied or warns if not. The cache reset helper calls `regmap_reinit_cache()` with the same regmap config.

## Dependencies
The file depends on Linux I2C, MFD core, regmap, devres allocation, and WM8400 private/audio headers. I2C portions are compiled under `IS_ENABLED(CONFIG_I2C)`. It expects any board-specific setup to arrive through `struct wm8400_platform_data`.

## Integration points
The main integration point is the `"wm8400-codec"` child, which is registered through the MFD framework and receives access to the parent state. Platform initialization allows board code to configure external setup after chip validation and child registration. The exported cache reset helper is used by codec-side code when it needs to restore regcache defaults.

## Risks
Only the codec child is registered here; other WM8400 functions would require additional cells elsewhere. If platform initialization is absent the driver only warns, so boards may boot with incomplete external setup. The I2C driver name is `"WM8400"` while the ID string is `"wm8400"`, which is probably intentional but worth preserving carefully. No remove path is present, relying on devres and fixed-system-device assumptions.

## Test/build signals
Build coverage requires CONFIG_I2C for the bus front end and WM8400 headers. Runtime signals are successful I2C driver registration, chip ID read of `0x6172`, revision log, successful codec MFD child creation, and successful platform init when supplied. Cache reset can be checked by codec tests that call `wm8400_reset_codec_reg_cache()` and then observe regcache defaults restored.
