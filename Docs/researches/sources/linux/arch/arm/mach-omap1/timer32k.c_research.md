# Research: sources/linux/arch/arm/mach-omap1/timer32k.c

## Purpose
Implements the OMAP1 32 kHz timer as a clockevent source and the 32 kHz sync counter as a clocksource, sched_clock, and persistent clock provider.

## Important APIs/data structures
- Low-level helpers `omap_32k_timer_start()`, `omap_32k_timer_stop()`, and MMIO write wrappers.
- `clockevent_32k_timer`: clockevent device for the OS timer.
- `sync32k_cnt_reg`, `persistent_ts`, `cycles`, `persistent_mult`, `persistent_shift`: state for clocksource and persistent-clock conversion.
- `omap_read_persistent_clock64()`: persistent clock callback.
- `omap_init_clocksource_32k()` and `omap_32k_timer_init()`.

## Control flow
The file configures the 32 kHz OS timer as a oneshot/periodic clockevent with `INT_OS_TIMER`. For OMAP16xx, `omap_32k_timer_init()` also maps the sync timer block, enables `omap_32ksync_ick` if available, detects the correct counter register layout by revision bits, registers the sync counter as a 32-bit MMIO clocksource, installs sched_clock and persistent clock callbacks, and finally enables the clockevent if initialization succeeded.

## Dependencies
Relies on IRQ, clocksource, clockevents, sched_clock, persistent clock registration, MMIO access, `clk_get`, and OMAP hardware constants from local headers.

## Integration points
Called from `omap1_timer_init()` as the preferred timer path. Supplies multiple kernel timekeeping hooks, including persistent time across PM events.

## Risks
Support is intentionally limited: comments state OMAP1510 lacks the continuous sync timer, so accuracy and availability differ by SoC. Counter register offsets vary by IP revision and are inferred from revision bits. Failing to map or clock the sync counter degrades timer selection.

## Test/build signals
Runtime logs include base-mapping failures and clocksource registration failures, plus an informational `OMAP clocksource: 32k_counter` line on success. Correct periodic ticks, sched_clock progression, and persistent-clock continuity are the functional signals.
