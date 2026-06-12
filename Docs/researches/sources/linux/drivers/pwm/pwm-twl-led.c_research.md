# Research: sources/linux/drivers/pwm/pwm-twl-led.c

## Purpose
This driver exposes TWL4030 and TWL6030 PWM-driven LED outputs through the PWM API. It is distinct from the generic TWL PWM driver because it controls LED-specific registers and terminal modes.

## Important APIs and Data Structures
The driver has no private state allocation beyond the PWM chip for TWL4030; TWL6030 uses request/free behavior encoded in ops. It uses TWL MFD I2C helpers, LED enable/control registers, and two operation tables: `twl4030_pwmled_ops` and `twl6030_pwmled_ops`.

## Control Flow
Probe chooses operations and channel count from `twl_class_is_4030()`: TWL4030 exposes two LED PWMs and TWL6030 exposes one. TWL4030 apply rejects inverted polarity, writes on/off timing bytes into the LED module, and sets or clears LEDEN bits. TWL6030 apply rejects polarity changes, writes the on-time byte, and sets LED mode to on or off. TWL6030 request forces LED mode off; free returns it to hardware mode.

## Dependencies
The driver depends on the TWL MFD API, platform probing, optional OF matching, and PWM core. All hardware access is through `twl_i2c_read_u8()`, `twl_i2c_write_u8()`, and `twl_i2c_write()`.

## Integration Points
OF compatibles are `ti,twl4030-pwmled` and `ti,twl6030-pwmled`; the platform name is `twl-pwmled`. The driver exposes LED terminals as PWM consumers may use them, but it does not register with the LED subsystem in this source.

## Risks
The source comments document major semantic limitations: no `.get_state()`, only relative duty, TWL6030 fixed 128-tick period usage, disabled output low, and duty 0 still generating one active tick. Period requests affect only duty scaling, not a programmable hardware period.

## Test and Build Signals
Runtime validation should exercise TWL4030 two-channel LEDEN bit manipulation, TWL6030 request/free mode transitions, duty mapping for 0% and 100%, and I2C error propagation. Build requires TWL MFD support.
