# Research: sources/linux/drivers/platform/x86/silicom-platform.c

## Purpose
This driver supports Silicom network appliances with a MEC170x embedded controller. It exposes front-panel multicolor LEDs, GPIO lines, fan RPM, temperature, firmware/efuse status, and a microcontroller power-cycle command through standard Linux subsystems and sysfs.

## Important APIs/Data Structures
`struct silicom_platform_info` carries the DMI-selected I/O base/length, LED templates, GPIO chip, GPIO channel mapping, and GPIO count. MEC indirect access uses `mec_io_mutex`, `MEC_ADDR`, `EC_ADDR_MSB/LSB`, and data offsets. LED definitions are `struct led_classdev_mc` arrays with `struct mc_subled` channel mappings. `silicom_gpio_chip` implements GPIO operations.

## Control Flow
DMI callbacks select a platform-info structure before module init creates a bundled platform device. Probe reserves the MEC I/O region, validates EC magic `0x5a`, registers DMI-selected multicolor LEDs, registers the GPIO chip with channel mapping, and registers a hwmon device. Sysfs attributes read efuse status, firmware version, or trigger a UC power cycle by writing EC registers.

## Dependencies
The driver depends on DMI, raw I/O port access, GPIO driver APIs, multicolor LED class, hwmon, sysfs attribute groups, bitfield helpers, and managed resource APIs.

## Integration Points
LED class devices are named `platled::*`. GPIO names describe board signals such as SFP presence/fault and modem reset/disable lines. HWMON exposes fan speed and thermostat temperature labels. Platform sysfs exposes `efuse_status`, `uc_version`, and writable `power_cycle`.

## Risks
All hardware access uses fixed MEC I/O ports and board-specific channel encodings. GPIO direction is inferred from encoded register offset, so mapping errors can make outputs appear as inputs or vice versa. LED/GPIO templates are copied from `__initdata`, making probe-time registration order important. The `power_cycle` attribute can intentionally reset the microcontroller.

## Test/Build Signals
Build requires DMI, GPIO, LED multicolor, and hwmon support. Runtime signals include DMI match, successful I/O reservation, valid MEC magic, LED/GPIO/hwmon device registration, and sane `uc_version`/temperature/fan readings.
