# Research: sources/linux/drivers/clocksource/sh_tmu.c

## Purpose
- Implements the SuperH TMU block as a combined clockevent and clocksource driver using separate hardware channels.
- Supports both standard TMU and SH3 TMU register layouts.

## Important APIs and Data Structures
- `struct sh_tmu_device` holds the mapped block, functional clock, derived rate, model kind, shared start/stop lock, and channel objects.
- `struct sh_tmu_channel` tracks the per-channel base, IRQ, periodic reload value, embedded `clock_event_device`, embedded `clocksource`, and a small enable reference count.
- Important helpers are `sh_tmu_enable()`, `sh_tmu_set_next()`, `sh_tmu_register_clocksource()`, and `sh_tmu_register_clockevent()`.

## Control Flow
- `sh_tmu_setup()` parses DT or platform data, prepares/enables the functional clock to determine `rate / 4`, maps registers, allocates channels, and assigns channel 0 to clockevents and channel 1 to the clocksource.
- Clocksource enable starts the channel as a free-running down-counter and `sh_tmu_clocksource_read()` inverts the 32-bit value to make it monotonic increasing.
- Clockevents support both periodic and one-shot modes by reprogramming `TCOR`/`TCNT` and toggling `TCR_UNIE`; the IRQ handler either disables or re-arms the interrupt depending on the active mode.

## Dependencies
- Depends on runtime PM, generic PM domains, Linux clocks, OF/platform probing, and SuperH early-platform support.
- Uses separate register offsets for SH3 versus later TMU models when accessing the shared `TSTR`.

## Integration Points
- Registered as a platform driver for both legacy IDs (`sh-tmu`, `sh-tmu-sh3`) and the DT compatible `renesas,tmu`.
- Integrates with the clocksource core through explicit enable/disable/suspend/resume hooks and with clockevents through a requested per-channel IRQ.
- Also supports earlytimer retention via `sh_early_platform_init("earlytimer", ...)`.

## Risks
- The `enable_count` reference tracking is small but critical because clocksource and clockevent users can overlap on the same device power state.
- The driver hard-codes channel role assignment rather than choosing dynamically based on IRQ topology or channel count.
- All rate calculations assume the timer runs at `fck / 4`; mismatched clock tree descriptions would directly skew both source and event timing.

## Test/Build Signals
- Build-time signals are the platform driver, OF table, legacy IDs, and `subsys_initcall()`.
- Runtime logs state which channels are used for clock events and clock source and report IRQ request errors with channel numbers.
- Suspend/resume hooks on both roles are present and should be part of platform validation.
