# Research: sources/linux/drivers/video/backlight/pandora_bl.c

## Purpose
This file implements the OpenPandora handheld backlight driver. The hardware path is TWL4030 PWM0 driving a TPS61161 LED backlight controller, so the driver exposes a Linux backlight device while programming TWL PWM and interrupt bridge registers directly.

## Important APIs and Data Structures
The only private state is `struct pandora_private`, which tracks whether the backlight was previously off through `PANDORABL_WAS_OFF`. The backlight core entry point is `pandora_backlight_update_status()`, registered through `struct backlight_ops pandora_backlight_ops`. Probe allocates state with `devm_kmalloc()` and registers the device with `devm_backlight_device_register()`.

Important constants include `MIN_VALUE`, `MAX_VALUE`, and `MAX_USER_VALUE`, which map user-visible brightness to the narrower hardware PWM duty-cycle range. TWL register constants such as `TWL_PWM0_ON`, `TWL_PWM0_OFF`, `TWL_INTBR_GPBR1`, and `TWL_INTBR_PMBR1` define the register-level integration.

## Control Flow
`pandora_backlight_probe()` allocates private data, registers a raw backlight, initializes PWM period/on position, sets default brightness to maximum, invokes `backlight_update_status()`, and finally muxes the TWL pin to PWM0.

`pandora_backlight_update_status()` clamps brightness, forces brightness to zero when the backlight core reports power-off, framebuffer blank, or suspend state, and then either disables PWM output/clock or enables PWM and writes the duty-cycle register. On transition from off to on it first writes maximum duty cycle, enables clock before output, sleeps through the TPS61161 single-wire detection window, then applies the requested level.

## Dependencies
The driver depends on the Linux backlight, platform driver, delay, and TWL MFD APIs. It requires TWL4030 register access through `twl_i2c_read_u8()` and `twl_i2c_write_u8()`. It is bound as platform device `pandora-backlight`.

## Integration Points
The integration surface is the backlight subsystem. The driver also depends on board/platform registration that creates the `pandora-backlight` platform device and on the TWL4030 MFD being available. Power management is delegated to the backlight core through `BL_CORE_SUSPENDRESUME`.

## Risks
TWL I2C read/write return values are not checked, so failed register writes are invisible to callers. The driver relies on strict sequencing for clock/output enable and TPS61161 calibration; reordering can cause no light or unintended controller mode switching. There is no explicit remove or shutdown path, so teardown relies on devm cleanup and current hardware state.

## Test and Build Signals
Build coverage comes from compiling the platform driver with TWL MFD and backlight support enabled. Runtime validation should exercise brightness zero, nonzero brightness, suspend/resume blanking, and transition from off to on. Useful signals are successful creation of `/sys/class/backlight/pandora-backlight`, visible brightness changes, and absence of TWL I2C errors during boot.
