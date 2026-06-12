# Research: sources/linux/drivers/pwm/pwm-iqs620a.c

## Purpose
PWM subdevice driver for the Azoteq IQS620A MFD. It controls the GPIO3/LTX PWM output with a fixed 1 ms period and 8-bit duty scale.

## Important APIs/Data Structures
- `struct iqs620_pwm_private` stores parent `iqs62x_core`, device, notifier block, mutex, and cached duty scale.
- `iqs620_pwm_init()` writes duty and PWM output enable bits.
- PWM ops are `.apply` and `.get_state`; a notifier restores state after parent device reset.

## Control Flow
Probe gets the parent MFD data, allocates a one-channel chip, reads current enable/duty, initializes the mutex, registers a reset notifier with cleanup, and adds the PWM chip. Apply rejects inverted polarity and periods below 1 ms, converts duty into 0..256 scale, treats disabled as scale 0, writes duty/enable under mutex, and caches the scale. get_state reports enabled only when cached scale is nonzero. The notifier replays cached configuration after `IQS62X_EVENT_SYS_RESET`.

## Dependencies
Depends on the IQS62x MFD core, parent regmap, blocking notifier chain, platform subdevice registration, mutex, and PWM core.

## Integration Points
Platform driver name/alias is `iqs620a-pwm`. It is registered as an MFD child and integrates with the parent reset notification mechanism.

## Risks
The hardware cannot generate 0% duty while enabled, so low/zero duty disables the output and relies on an external pull-down. Period is fixed to 1 ms. Changes take effect immediately and can glitch. State readback is from driver cache, so external register changes outside notifier handling may not be reflected.

## Test/Build Signals
Build with IQS62x MFD and PWM support. Runtime tests should cover reset notifier replay, period/polarity validation, 0% duty disable behavior, probe from pre-enabled hardware, and cleanup unregistering notifier.
