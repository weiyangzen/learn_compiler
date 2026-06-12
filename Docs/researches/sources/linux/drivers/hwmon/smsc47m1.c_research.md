# Research: sources/linux/drivers/hwmon/smsc47m1.c

## Purpose

This file implements a Super-I/O/platform hwmon driver for SMSC LPC47M1xx-family fan sensors and PWM controls. It supports two-fan `smsc47m1` variants and three-fan `smsc47m2` variants.

## Important APIs and Data Structures

`struct smsc47m1_data` stores the base I/O address, chip type, cached fan counts, preload/minimum registers, divisors, PWM registers, and alarm bits. `struct smsc47m1_sio_data` carries detection results and the original activation state. Conversion macros translate fan preload and count values into RPM, divisor encodings into divisors, and PWM register fields into 0..255 duty values. The driver uses manually created sysfs groups for each detected fan and PWM output.

## Control Flow

Module init enters Super-I/O config space, detects supported device IDs, selects logical fan device `0x0A`, reads and possibly enables the base device, creates a platform device, and probes a platform driver. Platform probe reserves only the port ranges needed by the configured chip type, reads pin configuration registers to decide which fan/PWM groups exist, performs an initial cache update, creates the corresponding sysfs groups, and registers the hwmon device. On exit it unregisters the platform driver, restores the activation bit if it was initially disabled, and unregisters the device.

## Dependencies

The driver depends on raw I/O ports, platform devices, ACPI resource conflict checking, hwmon-sysfs, sysfs groups, mutexes, and module parameters.

## Integration Points

`force_id` can override Super-I/O ID detection. The sysfs surface is dynamic: fan groups expose input, min, divisor, and alarm; PWM groups expose value and enable; a common group exposes `alarms` and `name`.

## Risks

Alarm reads clear hardware alarm bits, which can surprise monitoring tools. Fan speed reporting is tied to PWM state because a zero duty cycle stops monitoring. Resource handling is intentionally sparse and chip-specific, so wrong type detection can miss conflicts. This source snapshot contains duplicated logging and a malformed duplicated function signature around `alarms_show()`, which is a build risk.

## Test and Build Signals

Build requires platform, hwmon, and I/O port support. Tests should cover detection IDs, LPC47M233 rejection, activation restore, pin-configuration-based sysfs groups, fan divisor changes preserving min RPM, PWM writes and enable inversion, alarm clear behavior, resource conflict checks, and compilation of this snapshot.
