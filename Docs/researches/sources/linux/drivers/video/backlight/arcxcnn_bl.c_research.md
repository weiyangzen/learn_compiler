# Research: sources/linux/drivers/video/backlight/arcxcnn_bl.c

## Purpose
This I2C driver controls Arctic Sands ARCxCnnnn-family backlight controllers, currently represented by ARC2C0608. It programs LED string enables, internal/PWM dimming configuration, current trim, filters, compensation, fade timing, and 12-bit brightness.

## Important APIs and Data Structures
`struct arcxcnn_platform_data` stores optional name, initial brightness, LED enable mask, and configuration bytes. `struct arcxcnn` stores client, backlight device, device pointer, and platform data. Important functions are `arcxcnn_update_field`, `arcxcnn_set_brightness`, `arcxcnn_bl_update_status`, `arcxcnn_parse_dt`, `arcxcnn_probe`, and `arcxcnn_remove`.

## Control Flow
Probe verifies SMBus byte-data support, resets the chip, loads platform data or allocates defaults from current chip registers, optionally overlays device-tree properties, clamps initial brightness, writes brightness LSB/MSB registers, writes configuration registers, applies LED enable bits, registers the backlight, and updates status. Brightness update writes the 12-bit current setpoint and sets standby based on `props.power`. Remove disables all strings, resets the device, sets brightness to zero, and updates status.

## Dependencies
The driver depends on I2C SMBus byte data, optional OF properties, backlight core, and device-managed allocation. Kconfig requires I2C.

## Integration Points
It binds to I2C id `"arc2c0608"` and OF compatible `"arc,arc2c0608"`. Device-tree properties such as `label`, `default-brightness`, `led-sources`, and `arc,*` configuration values feed initial hardware programming.

## Risks
Default setup reads several registers but does not validate negative SMBus read returns before casting into platform fields. `led-sources` uses `1 << sources[entry]`; invalid source indexes from DT can produce unintended masks because source values are not range-checked. Remove resets hardware after devm registration, then calls backlight update with brightness zero.

## Test and Build Signals
Signals include build with `CONFIG_BACKLIGHT_ARCXCNN`, probe with platform data and DT-only configuration, 12-bit brightness writes, standby behavior through `bl_power`, LED source mask programming, and error handling for failed I2C writes.
