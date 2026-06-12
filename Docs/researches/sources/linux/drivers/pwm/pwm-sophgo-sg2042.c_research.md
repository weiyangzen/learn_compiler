# Research: sources/linux/drivers/pwm/pwm-sophgo-sg2042.c

## Purpose
This driver supports Sophgo SG2042 and SG2044 PWM controllers with four channels. SG2042 exposes period and high-level period registers with normal polarity only; SG2044 adds output enable, output direction, and polarity registers.

## Important APIs and Data Structures
`struct sg2042_pwm_ddata` contains the MMIO base and fixed APB clock rate. `struct sg2042_chip_data` embeds the variant-specific `pwm_ops`, allowing SG2042 and SG2044 to share state conversion but differ in `.apply`.

## Control Flow
Probe chooses match data, maps MMIO, gets and enables the APB clock, takes an exclusive rate hold, validates the clock rate, optionally deasserts reset, marks the PWM chip atomic, and registers four channels. SG2042 apply rejects inverted polarity, writes zero period/high-period to stop output when disabled, or writes period and high-level period ticks. SG2044 apply writes polarity, period/duty, toggles PWMSTART off to refresh, and reenables output direction/start only for enabled states.

## Dependencies
The driver depends on platform MMIO, clock and reset providers, exclusive clock-rate management, 64-bit math, and the PWM core. Its arithmetic assumes the base clock is nonzero and not above one GHz.

## Integration Points
OF compatibles are `sophgo,sg2042-pwm` and `sophgo,sg2044-pwm`. The PWM core uses `.get_state()` for both variants, reconstructing enabled state from a nonzero period register and always reporting normal polarity in the current implementation.

## Risks
For SG2044, `.get_state()` does not read the SG2044 polarity or PWMSTART/OE registers, so reported state can be incomplete for inverted or output-disabled states. SG2042 disable pulls output high by writing zero period values as described in the comments. Tick values saturate at `U32_MAX`.

## Test and Build Signals
Runtime tests should distinguish SG2042 and SG2044 compatibles, verify disabled zero-register behavior, check SG2044 polarity writes, and confirm clock-rate validation. Build requires reset, clock, MMIO, and PWM support.
