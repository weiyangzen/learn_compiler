# Research: sources/linux/drivers/clocksource/scx200_hrt.c

## Purpose
- Provides a standalone module clocksource for the Geode SCx200 high-resolution timer.
- Exists primarily as a fallback when the platform TSC is unreliable.

## Important APIs and Data Structures
- `cs_hrt` is a single static `clocksource` with a 32-bit continuous counter read through I/O port access.
- Module parameters `mhz27` and `ppm` alter the nominal frequency and permit manual calibration.
- Important APIs are `scx200_cb_present()`, `request_region()`, `outb()/inl()`, and `clocksource_register_hz()`.

## Control Flow
- `init_hrt_clocksource()` checks that the SCx200 configuration block is present, reserves the timer I/O region, programs the timer mode register, computes the effective frequency, and registers the clocksource.
- The runtime read path is only `read_hrt()`, which returns the current 32-bit counter value from the configuration block.
- There is no paired clockevent or sched_clock path in this file.

## Dependencies
- Depends on the SCx200 support layer, I/O port resource management, and module support.
- Hardware access is entirely through legacy I/O instructions rather than MMIO or DT-provided resources.

## Integration Points
- Entered through `module_init(init_hrt_clocksource)`.
- Integrates only with the generic clocksource framework and lets timekeeping choose it if higher-rated sources are unstable or unavailable.

## Risks
- Frequency correctness is partially user-tunable through module parameters, which is useful but also means misconfiguration can silently skew timekeeping.
- The file does not provide a clockevent device, so it cannot stand alone as a full timer solution.
- Resource reservation failure is fatal because the implementation assumes exclusive ownership of the high-resolution timer ports.

## Test/Build Signals
- Build-time signals are the module parameters and `module_init()` entrypoint.
- Runtime logs clearly announce whether the driver enabled the 1 MHz or 27 MHz mode and what PPM adjustment was applied.
- Presence of `request_region()` and SCx200 config-block checks are the primary hardware-availability signals.
