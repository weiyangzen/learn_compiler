# Research: sources/linux/drivers/pwm/pwm-argon-fan-hat.c

## Purpose
`pwm-argon-fan-hat.c` exposes the Argon40 Fan HAT's I2C fan-speed control byte as a waveform-capable one-channel PWM provider with a fixed 30 kHz period.

## Important APIs/Data Structures
- `ARGON40_FAN_HAT_PERIOD_NS` defines the fixed period as 33333 ns.
- The hardware waveform representation is a single `u8` percentage.
- `argon_fan_hat_round_waveform_tohw()` converts duty length to 0-100 percent.
- `argon_fan_hat_round_waveform_fromhw()` converts percent back to a fixed-period waveform.
- `argon_fan_hat_write_waveform()` writes the duty byte over SMBus.

## Control Flow
I2C probe allocates one PWM chip, stores the `i2c_client` as driver data, and registers waveform ops. The PWM core handles state-to-waveform conversion. Setting a waveform rounds duty to an integer percent and writes it to register `0x80`.

## Dependencies
The driver depends on I2C SMBus byte writes, OF matching, and the PWM framework's waveform callback path. It intentionally omits `.read_waveform`.

## Integration Points
It binds to OF compatible `argon40,fan-hat` as an I2C driver named `argon-fan-hat`. PWM consumers interact through the generic waveform-capable PWM core.

## Risks
The controller must not be read because reads stop the fan, so hardware state cannot be queried. Period is fixed and offset/polarity are unsupported. Duty has only percentage resolution, and requests over the fixed period saturate to 100%.

## Test/Build Signals
Build requires `CONFIG_PWM_ARGON_FAN_HAT` with I2C and OF. Runtime tests should verify SMBus writes to `ARGON40_FAN_HAT_REG_DUTY_CYCLE`, fixed-period rounding through the PWM core, 0% and 100% cases, and absence of any readback path.
