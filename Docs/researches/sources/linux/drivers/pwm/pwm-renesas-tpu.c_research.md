# Research: sources/linux/drivers/pwm/pwm-renesas-tpu.c

## Purpose
This driver exposes Renesas TPU timer channels as four PWM outputs. It programs each timer channel into PWM mode, supports both PWM polarities, and handles 0% and 100% duty cycles by driving fixed inactive or active levels instead of leaving the timer running.

## Important APIs and Data Structures
`struct tpu_device` stores the platform device, shared register base, clock, spinlock, and four `struct tpu_pwm_device` channel records. Each `tpu_pwm_device` caches channel number, polarity, prescaler, period, duty, and timer state. The PWM callbacks are `request`, `free`, and `apply`.

## Control Flow
Probe allocates a four-channel chip, initializes the shared start-register spinlock, maps registers, gets the clock, enables runtime PM, and registers the PWM chip. Request initializes per-channel state. Apply handles polarity transitions by disabling before changing polarity, returns after disabling if requested, computes a prescaler and 16-bit period/duty in `tpu_pwm_config()`, updates only TGRA for duty-only changes, or fully restarts the timer for period/prescaler changes.

## Dependencies
The driver depends on platform MMIO resources, the common clock API, runtime PM, spinlocks for the shared `TPU_TSTR` register, and the PWM core. It uses 64-bit math to convert requested nanoseconds into TPU ticks.

## Integration Points
OF compatibles include `renesas,tpu-r8a73a4`, `renesas,tpu-r8a7740`, `renesas,tpu-r8a7790`, and generic `renesas,tpu`. The module alias is `platform:renesas-tpu-pwm`. The timer channel start/stop register is shared, so synchronization is local to the driver.

## Risks
Period requests beyond the four supported prescaler ranges fail. `tpu_pwm_disable()` calls `tpu_pwm_timer_start()` and ignores its return value, so a clock-enable failure there would not be reported. The code does not implement `.get_state()`, so it relies on PWM core cached state after requests.

## Test and Build Signals
Build requires clock, PM runtime, MMIO, and PWM support. Runtime signals include successful runtime PM enablement, stable start/stop behavior across multiple channels, correct fixed-level behavior for 0% and 100% duty, and no unexpected clock enable failures.
