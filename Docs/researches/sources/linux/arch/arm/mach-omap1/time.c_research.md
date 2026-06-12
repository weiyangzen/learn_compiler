# Research: sources/linux/arch/arm/mach-omap1/time.c

## Purpose
Implements OMAP1 timer initialization, including legacy MPU timer clockevent/clocksource support and fallback selection when the 32 kHz timer is unavailable.

## Important APIs/data structures
- `omap_mpu_timer_regs_t`: register layout for MPU timers.
- Helpers such as `omap_mpu_timer_start()`, `omap_mpu_timer_stop()`, and `omap_mpu_timer_read()`.
- `clockevent_mpu_timer1`: clockevent device backed by MPU timer 1.
- `omap_mpu_read_sched_clock()` and `clocksource_mmio_init()` use for MPU timer 2.
- `omap1_timer_init()`: top-level init calling clock, mux, and timer setup.

## Control flow
If `CONFIG_OMAP_MPU_TIMER` is enabled, the file defines a clockevent on timer1 and a free-running clocksource/sched_clock on timer2. `omap_mpu_timer_init()` gets `ck_ref`, halves the rate for PTV=0 semantics, initializes both timer1 interrupt-driven events and timer2 clocksource. `omap1_timer_init()` first initializes clocks and muxing, then tries `omap_32k_timer_init()`; on failure it falls back to the MPU timers.

## Dependencies
Uses generic clocksource/clockevents infrastructure, IRQ registration, clk framework, MMIO helpers, and local OMAP clock/mux init functions. It also depends on `omap_32k_timer_init()` from `timer32k.c`.

## Integration points
Forms the architecture timer-init entry for OMAP1 boards. Integrates with the generic kernel timekeeping framework and with OMAP clock initialization.

## Risks
This is transitional code balancing multiple timer implementations. It assumes specific clock relationships and uses direct delays around timer programming. The fallback arrangement means failures in the 32 kHz path silently switch timer strategy, which can complicate debugging.

## Test/build signals
Build is gated by `CONFIG_OMAP_MPU_TIMER`. Runtime signals include IRQ request failures, successful registration of `mpu_timer1`/`mpu_timer2`, and correct sched_clock/clockevent behavior. A log message appears only in the bogus fallback stub when configuration is inconsistent.
