# Research: sources/linux/drivers/pwm/pwm-clps711x.c

## Purpose
This driver supports the Cirrus Logic CLPS711X/EP7209 PWM outputs controlled through bitfields in a PMPCON register. It exposes two fixed-period channels.

## Important APIs/Data Structures
- `struct clps711x_chip` stores the PMPCON MMIO pointer and clock.
- `.request` stores the fixed period derived from the clock rate in `pwm->args.period`.
- `.apply` writes a 4-bit duty value for the selected channel.

## Control Flow
Probe allocates two PWMs, maps the PMPCON resource, gets the clock, installs ops, and registers the chip. Request validates a nonzero clock and records the fixed period. Apply rejects inverted polarity and any period other than the fixed period, converts duty to a 0-15 value when enabled, and writes the channel nibble.

## Dependencies
The driver depends on OF platform binding, MMIO access, the clock framework, and the PWM core.

## Integration Points
It binds to `cirrus,ep7209-pwm` and provides two PWM channels. Consumers must use the fixed period advertised in `pwm_args`.

## Risks
Only normal polarity and a fixed clock-derived period are supported. Duty resolution is only 4 bits. There is no `.get_state`, and the clock is not enabled in this driver before rate reads, so it depends on the provider exposing a usable rate.

## Test/Build Signals
Build requires `CONFIG_PWM_CLPS711X`. Runtime tests should cover request-time period initialization, invalid period rejection, disabled zero-duty writes, and both channel bit shifts in PMPCON.
