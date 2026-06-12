# Research: sources/linux/drivers/leds/leds-pca963x.c

## Purpose
This file implements LED support for PCA9632/9633/9634/9635 I2C LED drivers. It supports per-output PWM brightness and optional shared hardware blink via group PWM/frequency registers.

## Important APIs/Data Structures
`struct pca963x_chipdef` defines group PWM/frequency registers, LEDOUT base, LED count, and optional period scaling. `struct pca963x` stores the chip definition, mutex, I2C client, bitmap of LEDs on, and flexible array of `pca963x_led` objects. `struct pca963x_led` stores LED number, blinking state, and cached group duty/frequency values. Key functions include `pca963x_brightness()`, `pca963x_blink()`, `pca963x_power_state()`, `pca963x_led_set()`, `pca963x_blink_set()`, and `pca963x_register_leds()`.

## Control Flow
Probe selects chip definition from I2C ID, validates child-node count, allocates the state and per-child LED array, clears LEDOUT registers, powers down MODE1 initially, and registers child LEDs. Registration configures MODE2 output mode/inversion from device properties, optionally enables blink support when `nxp,hw-blink` is present, and registers each child by `reg`. Brightness writes update per-output PWM or LEDOUT state and then power the oscillator up/down based on whether any LEDs remain on. Hardware blink writes shared group registers and routes the LED to group PWM mode.

## Dependencies
The driver depends on I2C SMBus operations, LED class extended registration, fwnode/OF child parsing, device properties (`nxp,period-scale`, `nxp,hw-blink`, `nxp,totem-pole`, `nxp,inverted-out`), mutexes, and simple PM sleep ops.

## Integration Points
Child fwnodes define LED outputs by `reg`; names use fwnode data with a backwards-compatible default label. Suspend sets MODE1 sleep, and resume clears it. User space sees regular LED class brightness and, when enabled, blink_set.

## Risks
Hardware blink is shared across blinking LEDs even though the LED subsystem presents per-LED blink callbacks; the last configured group timing affects all LEDs in group blink mode. The chip definition array is global and `period-scale` mutates `chipdef->scaling`, so multiple devices of the same type could share altered scaling. Some SMBus reads are stored in `u8` variables without explicit negative checks in helper paths. Probe clears all LEDOUT registers, so it does not preserve firmware LED state.

## Test/Build Signals
Build signals include I2C and PM support. Runtime signals include DT child-count validation, MODE2 property writes, LEDOUT clearing, correct oscillator power state changes, optional blink timing writes to GRPPWM/GRPFREQ, and suspend/resume sleep-bit updates.
