# Research: sources/linux/drivers/pwm/pwm-visconti.c

## Purpose
This driver supports the Toshiba Visconti PWM controller with four channels. The hardware has a fixed 1 MHz input clock divided by 1, 2, 4, or 8 and shadowed period/duty updates that become active when the period register is written.

## Important APIs and Data Structures
`struct visconti_pwm_chip` stores only the MMIO base. Register macros address per-channel period (`PCSR`), duty (`PDUT`), and control (`PWMC`) registers. `visconti_pwm_ops` provides `.apply` and `.get_state`.

## Control Flow
Probe maps MMIO, allocates a four-channel chip, assigns ops, and registers it. Apply disables by writing zero to `PCSR`; otherwise it caps requested period to the hardware maximum, clamps duty to period, converts nanoseconds to microsecond ticks, picks the smallest divider that fits 16 bits, writes polarity/divider control, writes duty, and finally writes period to trigger an atomic shadow update. `get_state()` reads the three registers and reconstructs period, duty, polarity, and enabled state.

## Dependencies
The driver depends on platform MMIO, OF matching, bit operations, and the PWM core. There are no clock or reset APIs because the input clock is fixed by hardware assumptions in the source.

## Integration Points
The OF compatible is `toshiba,visconti-pwm`, and the platform alias is `pwm-visconti`. The driver supports both normal and inverted PWM polarity through `PIPGM_PWMC_PWMACT`.

## Risks
`get_state()` always sets `state->enabled = true` even when `PCSR` is zero, so disabled state reporting appears incomplete. Requested periods below one microsecond become zero after division and return `-ERANGE`. The period is capped rather than rejected when above hardware maximum.

## Test and Build Signals
Runtime checks should include disabled-state reporting, polarity round trips, sub-microsecond rejection, maximum-period clamping, and atomic update behavior when writing `PCSR`. Build requires only MMIO platform and PWM core support.
