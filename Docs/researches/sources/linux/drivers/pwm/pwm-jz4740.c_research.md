# Research: sources/linux/drivers/pwm/pwm-jz4740.c

## Purpose
Ingenic JZ4740/JZ4725B/X1000 PWM driver built on the TCU timer block. It exposes SoC-specific channel counts and uses per-channel timer clocks.

## Important APIs/Data Structures
- `struct soc_info` supplies channel count.
- `struct jz4740_pwm_chip` stores the parent TCU regmap and flexible array of per-channel clocks.
- PWM ops are `.request`, `.free`, and `.apply`.
- TCU register macros come from Ingenic MFD headers.

## Control Flow
Probe gets SoC match data, allocates the PWM chip and clock pointer array, obtains the parent TCU regmap, and registers. Request checks the optional `ingenic,pwm-channels-mask` on the parent, gets/enables `timer%u` clock, and stores it. Apply computes a clock rate that fits a 16-bit period, disables the channel, sets the timer clock rate, resets count, writes duty/period, sets abrupt shutdown, programs initial polarity semantics, and re-enables if requested. Free disables and releases the channel clock.

## Dependencies
Depends on Ingenic TCU MFD/syscon regmap, per-timer clocks, OF match data, and PWM core.

## Integration Points
OF compatibles are `ingenic,jz4740-pwm`, `ingenic,jz4725b-pwm`, and `ingenic,x1000-pwm`. Channel availability can be constrained by the parent MFD property `ingenic,pwm-channels-mask`.

## Risks
Apply does not wait for the currently running period before reconfiguration. It relies on `clk_round_rate()` rounding down, which the generic clock API does not guarantee. Duty is clamped below period, so 100% duty is approximated. Polarity handling is encoded through TCU initial-level behavior and enable state.

## Test/Build Signals
Build with Ingenic TCU MFD and clock drivers. Runtime tests should cover masked channels returning `-EBUSY`, rate rounding/setting failures, per-channel request/free, and waveform polarity on enabled versus disabled states.
