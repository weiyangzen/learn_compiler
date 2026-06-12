# Research: sources/linux/drivers/iio/dac/vf610_dac.c

## Purpose
This file implements a platform/MMIO IIO DAC driver for the Freescale Vybrid VF610 DAC. It exposes one voltage output channel, a 12-bit raw register field, fixed scale, conversion mode selection, and suspend/resume handling.

## Important APIs and Data Structures
`struct vf610_dac` stores the device, mapped registers, clock, conversion mode, and mutex. Register macros define `STATCTRL`, enable/reference/low-power bits, and the 12-bit `DAT0` value field. `vf610_conversion_mode` is an IIO enum with `high-power` and `low-power`.

## Control Flow
Probe allocates an IIO device, maps the MMIO resource, enables the `dac` clock, initializes IIO metadata and the mutex, calls `vf610_dac_init()`, and registers the IIO device. Raw reads either return the current MMIO data field or the fixed 3300 mV / 2^12 scale. Raw writes store the masked 12-bit value. Suspend disables the DAC and clock; resume enables the clock and reinitializes the DAC.

## Dependencies
The driver uses platform device APIs, devm MMIO mapping, common clock APIs, IIO core/sysfs helpers, and PM sleep ops. It includes regulator headers but does not use a regulator in this implementation.

## Integration Points
The OF match table binds `fsl,vf610-dac`. Userspace sees an output voltage raw attribute, shared scale, and `conversion_mode` enum. The driver registers through `module_platform_driver()` and uses `pm_sleep_ptr()` for PM callbacks.

## Risks
Raw writes mask values with `VF610_DAC_DAT0()` without rejecting out-of-range or negative inputs, so callers may see truncation rather than `-EINVAL`. Resume resets conversion mode to low power and does not restore a previous raw output value. Scale is hard-coded to a typical 3.3 V reference.

## Test/Build Signals
Build requires platform, clock, MMIO, PM, and IIO support. Runtime checks include successful resource mapping, `dac` clock enable, IIO registration, conversion mode toggling updating LPEN, suspend/resume, and raw value readback from the register.
