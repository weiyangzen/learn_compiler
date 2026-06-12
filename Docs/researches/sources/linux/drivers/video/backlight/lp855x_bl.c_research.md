# Research: sources/linux/drivers/video/backlight/lp855x_bl.c

## Purpose
`lp855x_bl.c` supports multiple Texas Instruments LP855x backlight controllers. It configures device registers/EPROM, supports register- or PWM-based brightness control, and exposes chip/mode diagnostics.

## Important APIs/Data Structures
`struct lp855x` stores the I2C client, device config, platform data, PWM handle, backlight device, and chip name. `struct lp855x_device_config` describes per-chip brightness/control registers, ROM ranges, and optional pre/post init hooks. `lp855x_bl_ops` updates brightness.

## Control Flow
Probe identifies the chip from I2C/OF/ACPI data, parses platform or firmware data, initializes optional PWM, powers/configures the chip, registers the backlight, and creates sysfs attributes. `lp855x_configure()` writes initial brightness, device-control mode, optional ROM programming bytes within validated ranges, and chip-specific hooks. Updates either write a brightness register or apply PWM duty cycle.

## Dependencies
It depends on I2C SMBus operations, PWM, OF/ACPI/device-property parsing, sysfs attributes, and the backlight class.

## Integration Points
The driver supports I2C IDs and OF compatibles for LP8550/1/2/3/5/6/7 variants and ACPI IDs. Userspace sees standard backlight attributes plus `chip_id` and `bl_ctl_mode`.

## Risks
Firmware-provided ROM programming is powerful and must stay within valid chip ranges. PWM and register modes have different enable paths. Incorrect chip identification can write incompatible control registers.

## Test/Build Signals
Build requires I2C, PWM, ACPI/OF as configured, and backlight support. Runtime signals include successful chip match, mode attribute correctness, optional ROM writes, and brightness changes through the selected control mode.
