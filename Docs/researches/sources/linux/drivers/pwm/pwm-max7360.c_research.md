# Research: sources/linux/drivers/pwm/pwm-max7360.c

## Purpose
PWM child driver for the MAX7360 multi-function device. It exposes eight fixed-period PWM outputs using the modern PWM waveform callbacks.

## Important APIs/Data Structures
- `struct max7360_pwm_waveform` stores hardware duty steps and enabled state.
- PWM ops use `.sizeof_wfhw`, `.request`, `.round_waveform_tohw`, `.round_waveform_fromhw`, `.read_waveform`, and `.write_waveform`.
- Parent regmap and MAX7360 register macros provide register access.

## Control Flow
Probe obtains the parent regmap, reuses the parent OF node for PWM provider topology, allocates an eight-channel chip, stores regmap as drvdata, and registers. Request forces per-port PWM configuration instead of global PWM configuration. Round-to-hardware maps fixed 2 ms period and 0-offset requests into 0..255 duty steps. Write writes duty first when enabled, then toggles the GPIO control bit. Read reads enable from GPIO control and duty from the per-channel PWM register.

## Dependencies
Depends on MAX7360 MFD parent, regmap, platform child devices, OF-node sharing, and PWM waveform API.

## Integration Points
The PWM device has no separate DT node; it deliberately uses the parent MFD node so phandle consumers resolve correctly. It shares the MAX7360 register map with other MFD functions.

## Risks
Only normal polarity, fixed 2 ms period, and zero offset are supported. Disabled outputs become Hi-Z immediately. New duty values apply at the next cycle, so read/write timing may not reflect instantaneous output. Parent register ownership must remain coordinated.

## Test/Build Signals
Build with MAX7360 MFD and PWM waveform API support. Runtime tests should cover fixed-period rounding, 100% duty special case, disabled waveform encoding, parent OF-node reuse, and per-channel request register writes.
