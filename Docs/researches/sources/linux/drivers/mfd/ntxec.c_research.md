# Research: sources/linux/drivers/mfd/ntxec.c

## Purpose
This file is the I2C MFD core for Netronix embedded controllers found in some e-book readers. It sets up regmap access, detects supported firmware versions, registers RTC/PWM children, and optionally implements system poweroff and restart.

## Important APIs and Data Structures
Global `poweroff_restart_client` stores the controller used for poweroff/restart callbacks. `ntxec_poweroff()` writes the poweroff register and sleeps long enough for shutdown. `ntxec_restart()` writes the reset command through a restart notifier. `regmap_config` describes the normal big-endian 8-bit register, 16-bit value map. `regmap_config_noack` wraps a regmap for firmware that does not acknowledge writes. Child arrays are `ntxec_subdev[]` for RTC plus PWM and `ntxec_subdev_pwm[]` for PWM-only firmware.

## Control Flow
Probe allocates `struct ntxec`, initializes normal I2C regmap, reads `NTXEC_REG_VERSION`, selects children and optional no-ack wrapper by firmware version, logs detection, and if the OF node is a system power controller writes `POWERKEEP`, installs global poweroff/restart callbacks if available, and registers the restart handler. It stores client data and adds selected children. Remove clears poweroff/restart registration when removing the owning client.

## Dependencies
The file depends on I2C, regmap, MFD core, reboot notifier APIs, PM poweroff hook, OF system-power-controller detection, unaligned big-endian helpers, and public `linux/mfd/ntxec.h` version constants.

## Integration Points
Child drivers bind to `ntxec-rtc` and `ntxec-pwm`. System integration occurs through `pm_power_off` and the restart handler when the device tree marks this EC as the power controller.

## Risks
Only three firmware versions are supported; unknown versions fail probe. `pm_power_off` is a global legacy hook, and conflicts are only logged. `poweroff_restart_client` is global, so multiple EC instances cannot independently manage poweroff. The restart path intentionally sends only one byte of the reset value due to observed I2C errors, which is firmware-specific behavior.

## Test and Build Signals
Build with I2C, regmap, MFD core, and optional RTC/PWM children. Runtime validation includes firmware detection, child selection by version, POWERKEEP write on system-power-controller nodes, and controlled poweroff/restart tests on supported hardware.
