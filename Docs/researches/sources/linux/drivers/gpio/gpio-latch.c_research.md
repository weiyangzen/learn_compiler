# Research: sources/linux/drivers/gpio/gpio-latch.c

## Purpose
This driver implements a virtual output-only gpiochip backed by latch hardware controlled through existing GPIO lines. A set of shared data GPIOs feeds one or more latch devices, and clock GPIOs select which latch captures the current data pattern.

## Important APIs/Data Structures
`struct gpio_latch_priv` stores the exported gpiochip, arrays of clock and latched GPIO descriptors, number of data lines per latch, timing properties, a shadow bitmap, and either a mutex or spinlock. Important functions include `gpio_latch_set_unlocked`, sleeping and non-sleeping set wrappers, `gpio_latch_can_sleep`, and probe.

## Control Flow
Probe acquires `clk-gpios` and `latched-gpios`, computes exported GPIO count as clocks times data lines, allocates a shadow bitmap, selects mutex or spinlock protection based on whether any underlying GPIO can sleep, clamps setup/clock delays, fills output-only gpiochip methods, and registers it. A set updates the shadow bit, writes all data lines for that latch, pulses the clock, and returns any underlying GPIO error.

## Dependencies
It depends on GPIO consumer arrays, gpiolib provider APIs, firmware properties, `ndelay`, and platform-device matching.

## Integration Points
The OF compatible is `gpio-latch`. The driver consumes physical GPIOs while re-exporting virtual GPIOs, so it is both a GPIO consumer and provider.

## Risks
Delay properties are capped at 5000 ns because the non-sleeping path uses `ndelay` in atomic context. All data lines for a latch are rewritten on every single output change. Correct behavior depends on the firmware ordering of clock and latched GPIO arrays.

## Test/Build Signals
Build signal is platform driver registration. Runtime tests should cover sleep-capable and atomic underlying GPIOs, delay clamping warnings, exported GPIO count calculation, shadow bitmap updates, clock pulse timing, and output-only direction reporting.
