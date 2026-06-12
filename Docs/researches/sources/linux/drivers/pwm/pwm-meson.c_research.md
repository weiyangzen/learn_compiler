# Research: sources/linux/drivers/pwm/pwm-meson.c

## Purpose
Amlogic Meson PWM controller driver. It models each PWM channel as mux/divider/gate clocks plus high/low counters, supporting legacy and newer clock descriptions.

## Important APIs/Data Structures
- `struct meson_pwm_channel` stores computed rate, high/low counts, constant/inverted flags, and clock mux/divider/gate objects.
- `struct meson_pwm_data` supplies parent clock names or channel-init callback and flags for constant/polarity support.
- `struct meson_pwm` stores SoC data, two channels, MMIO base, and a spinlock for shared `REG_MISC_AB` updates.
- PWM ops are `.request`, `.free`, `.apply`, and `.get_state`.

## Control Flow
Probe allocates a two-channel chip, maps MMIO, initializes spinlock, selects SoC data, initializes channels either by registering internal mux/divider/gate clocks or by acquiring external S4 clocks, then registers. Request prepares/enables the channel clock; free disables it. Apply records requested polarity, disables or emulates inverted-disabled output on older hardware, otherwise calculates the needed clock rate and high/low counts, sets the channel clock rate, writes counters, and updates enable/constant/invert bits under lock. get_state reads enable/polarity bits and counters and converts counts using the channel clock rate.

## Dependencies
Depends on OF match data, common clock provider/consumer APIs, MMIO, spinlocks, and PWM core.

## Integration Points
Supports many Meson compatibles, including obsolete legacy compatibles and newer `*-v2` variants. It registers internal clocks for older bindings and consumes clocks directly for S4.

## Risks
Some hardware lacks polarity and constant-output support; inverted disabled state is approximated rather than exact. Setting duty disables/re-enables output according to file comments. Shared `REG_MISC_AB` requires correct spinlock use across clock framework callbacks and PWM operations. get_state cannot infer polarity on hardware without polarity bit and defaults normal.

## Test/Build Signals
Build with Meson clock support and PWM core. Runtime tests should cover legacy vs v2 clock init, S4 external clocks, constant 0%/100%, inverted disabled emulation, get_state polarity on both hardware classes, and shared-register locking under concurrent channels.
