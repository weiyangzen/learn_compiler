# Research: sources/linux/drivers/staging/greybus/pwm.c

## Purpose
`pwm.c` exposes a Greybus PWM protocol CPort as a Linux `pwm_chip`. It queries the remote PWM count and forwards PWM request/free/apply operations to Greybus.

## Important APIs/Data Structures
- `struct gb_pwm_chip` embeds a `pwm_chip` and stores the Greybus connection.
- `gb_pwm_get_npwm()` queries the highest PWM id and returns count plus one.
- Greybus helpers implement activate, deactivate, config, polarity, enable, and disable operations.
- `gb_pwm_ops` provides `.request`, `.free`, and `.apply`.

## Control Flow
Probe creates and enables a Greybus connection, queries number of PWMs, allocates a `pwm_chip`, stores it as gbphy data, installs ops, registers the chip, and drops gbphy runtime PM. Request activates the remote PWM. Free warns if still enabled and deactivates it. Apply disables the PWM before changing polarity when needed, clamps 64-bit Linux period/duty values to Greybus 32-bit limits, configures duty/period, and enables if requested. Enable holds a runtime PM reference until disable releases it. Remove resumes the gbphy device, removes/puts the chip, disables/destroys the connection.

## Dependencies
- gbphy runtime/device helpers from `gbphy.h`.
- Linux PWM core and Greybus PWM protocol definitions.

## Integration Points
- Binds through `gbphy_driver` to `GREYBUS_PROTOCOL_PWM`.
- Registers a dynamically allocated `pwm_chip` parented by the gbphy child device.

## Risks
- Period and duty are silently clamped to `U32_MAX` and duty to period because Greybus accepts only 32-bit values.
- PM reference lifetime spans enabled PWM state; errors during enable/disable paths can affect autosuspend behavior.
- `gb_pwm_get_npwm()` treats remote `count` as highest id, not number of channels.
- Freeing an enabled PWM only warns, then deactivates.

## Test/Build Signals
- Build requires PWM core and gbphy symbols.
- Runtime tests should cover count query, request/free, polarity change while enabled, duty/period clamping, enable/disable PM pairing, and remove while PWMs are active.
