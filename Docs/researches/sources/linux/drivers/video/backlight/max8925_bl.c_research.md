# Research: sources/linux/drivers/video/backlight/max8925_bl.c

## Purpose
`max8925_bl.c` controls the Maxim MAX8925 PMIC backlight output. It programs brightness, mode, and optional frequency settings through the parent MFD register interface.

## Important APIs/Data Structures
`struct max8925_backlight_data` stores the parent chip pointer, current brightness, and optional regulator/current configuration. `max8925_backlight_ops` provides update/get. Device-tree helper `max8925_backlight_dt_init()` parses platform configuration when present.

## Control Flow
Probe obtains parent MFD data and platform configuration, allocates state, registers a raw backlight with max 255, initializes brightness, and applies hardware settings. Brightness updates write zero/off state or enable and set the requested brightness, updating cached state.

## Dependencies
It depends on the MAX8925 MFD interface, platform devices, optional OF parsing, and the backlight class.

## Integration Points
The MAX8925 MFD creates the `max8925-backlight` platform child. Userspace controls brightness through the standard backlight class.

## Risks
Platform/device-tree configuration must match board current and frequency requirements. The driver caches brightness and does not perform full hardware readback. Register writes can affect shared PMIC state through the parent.

## Test/Build Signals
Build requires MAX8925 MFD headers. Runtime signals include successful platform child probe, configuration register writes, and brightness transitions between zero and nonzero states.
