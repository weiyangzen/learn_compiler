# Research: sources/linux/drivers/pwm/pwm-bcm2835.c

## Purpose
This driver supports the BCM2835/Raspberry Pi PWM controller with two channels. It programs range, data, mode, polarity, and enable bits from PWM state.

## Important APIs/Data Structures
- `struct bcm2835_pwm` stores MMIO base, clock, and cached exclusive clock rate.
- `bcm2835_pwm_apply()` converts period and duty to clock cycles and writes per-channel registers.
- `bcm2835_pwm_ops` provides `.apply`; PM ops disable and re-enable the clock.

## Control Flow
Probe maps MMIO, gets and enables the clock, obtains exclusive clock-rate ownership, caches the rate, marks the chip atomic, and registers two channels. Apply validates the maximum period that keeps cycle conversion in 32 bits, rejects periods below two cycles, writes `PERIOD()` and `DUTY()`, updates the per-channel control byte to PWM mode, applies polarity, and sets or clears enable.

## Dependencies
The driver depends on OF matching, MMIO accessors, the clock framework with exclusive rate ownership, PM sleep callbacks, and the PWM core.

## Integration Points
It binds to `brcm,bcm2835-pwm` and exposes two channels. The driver is marked atomic, allowing use through `pwm_apply_atomic()` if consumers need that path.

## Risks
There is no `.get_state`, so actual hardware state is not read back. The cached clock rate assumes exclusivity prevents rate changes. Period conversion uses rounded cycles, so requested values are approximate. Too-small or too-large periods fail with `-EINVAL`.

## Test/Build Signals
Build requires `CONFIG_PWM_BCM2835`. Runtime tests should cover both channels, normal and inverted polarity bits, period minimum and maximum bounds, suspend/resume clock behavior, and atomic apply use.
