# Research: sources/linux/drivers/pwm/pwm-airoha.c

## Purpose
`pwm-airoha.c` drives the Airoha EN7581 PWM/flash generator block for GPIO and SIPO-backed outputs. It exposes 33 PWM channels while sharing only eight hardware waveform generator buckets.

## Important APIs/Data Structures
- `struct airoha_pwm` stores the syscon regmap, initialized-channel bitmap, eight bucket records, and per-channel bucket mapping.
- `struct airoha_pwm_bucket` tracks use count, period ticks, and duty ticks for a generator.
- Helper functions convert nanoseconds to 4 ms period ticks and 8-bit duty ticks.
- `airoha_pwm_ops` provides `.apply` and `.get_state`.

## Control Flow
Probe allocates `AIROHA_PWM_MAX_CHANNELS` PWMs and obtains the parent regmap. Apply disables by clearing the flash-map enable and releasing the bucket, or enables by validating normal polarity and minimum period, clamping the period to one second, converting period/duty to ticks, selecting or configuring a bucket, and mapping the channel to that bucket. SIPO channels additionally reinitialize the shift-register path so the flash map is applied.

## Dependencies
The driver depends on a parent syscon regmap, regmap bit operations, bitmap helpers, OF platform matching, and the PWM core. It selects MMIO regmap support through Kconfig.

## Integration Points
It binds to `airoha,en7581-pwm` and registers a PWM chip named through the device model. GPIO channels 0-15 and SIPO channels 16-32 are all exposed as PWM devices, but they converge on eight shared waveform buckets.

## Risks
Only eight distinct period/duty combinations can be active concurrently; a ninth distinct request may fail or reuse the best existing bucket depending on available state. Only normal polarity is supported. Period resolution is coarse at 4 ms ticks, and periods are capped at one second. Bucket reference accounting and SIPO refresh sequencing are correctness-critical.

## Test/Build Signals
Build requires `CONFIG_PWM_AIROHA` with regmap MMIO. Runtime tests should cover multiple channels sharing identical buckets, exhaustion of all eight buckets, SIPO initialization and shutdown, disable bucket release, minimum and maximum period handling, and `get_state()` reconstruction from flash-map and bucket registers.
