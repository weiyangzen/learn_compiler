# Research: sources/linux/drivers/pwm/pwm-bcm-kona.c

## Purpose
`pwm-bcm-kona.c` drives Broadcom Kona PWM hardware with six channels and unusual trigger/smooth semantics. It simulates disable by programming zero duty because the hardware lacks a direct disable bit.

## Important APIs/Data Structures
- `struct kona_pwmc` stores MMIO base and clock.
- `kona_pwmc_prepare_for_settings()` and `kona_pwmc_apply_settings()` implement trigger-bit sequencing with 400 ns delays.
- `kona_pwmc_config()` computes prescale, period count, and duty count.
- `kona_pwm_ops` provides `.apply`.

## Control Flow
Probe maps MMIO, obtains the clock, temporarily enables it to set push/pull output type for all channels, disables it, and registers six PWMs. Apply handles polarity changes by disabling first when needed, programs polarity while clocked, simulates disable with zero duty/period, enables the clock before configuring a newly enabled channel, and writes prescale/period/duty followed by trigger application.

## Dependencies
The driver depends on OF platform binding, MMIO accessors, clock framework operations, nanosecond delays, and the PWM core.

## Integration Points
It binds to `brcm,kona-pwm`. Consumers see six PWM channels, but the driver does not provide `.get_state`, so the core relies on requested state after use.

## Risks
The hardware can produce constant high under some smooth/trigger combinations, so trigger sequencing is critical. Disable is simulated rather than a true hardware disable. The driver preserves older enable-before-configure behavior, which the comments note can glitch. External clock disable can leave the line pegged high or low depending on instant state.

## Test/Build Signals
Build requires `CONFIG_PWM_BCM_KONA`. Runtime checks should cover enable/disable line state, 400 ns trigger timing, prescaler bounds, polarity changes while enabled, and visible behavior when duty is zero.
