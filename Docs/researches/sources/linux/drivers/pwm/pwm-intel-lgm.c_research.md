# Research: sources/linux/drivers/pwm/pwm-intel-lgm.c

## Purpose
Intel LGM dedicated fan PWM controller driver. It exposes one PWM with fixed 2-wire period and normal polarity.

## Important APIs/Data Structures
- `struct lgm_pwm_chip` stores the regmap and fixed period.
- Register definitions cover fan control, enable, mode, duty, and max RPM fields.
- Helpers manage regmap enable, initial fan mode setup, clock enable cleanup, and reset deassert cleanup.
- PWM ops are `.apply` and `.get_state`.

## Control Flow
Probe maps MMIO, creates a regmap, gets/enables the clock, gets/deasserts reset, initializes fan mode/default RPM/fixed period, and registers one PWM. Apply rejects inverted polarity and periods shorter than the fixed period, disables on request, or scales duty into an 8-bit duty field and enables. get_state reads enable and duty from regmap and reports the fixed period and normal polarity.

## Dependencies
Depends on OF compatible `intel,lgm-pwm`, platform MMIO, regmap MMIO, clock, reset controller, and PWM core.

## Integration Points
Designed as a dedicated fan controller, not a general reusable timer. Device-managed actions reassert reset and disable the clock on teardown.

## Risks
Hardware has fixed period and no polarity change support. Duty changes can create a mixed first period. Disabled output is inactive. Apply accepts requested periods greater than the fixed period but still implements the fixed period, which consumers must tolerate.

## Test/Build Signals
Build with Intel LGM platform support, clk/reset/regmap. Runtime tests should verify fixed-period reporting, duty scaling endpoints, reset/clock cleanup, and rejection of inverted polarity or too-short periods.
