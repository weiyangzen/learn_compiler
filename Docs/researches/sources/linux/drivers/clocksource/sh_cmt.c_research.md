# Research: sources/linux/drivers/clocksource/sh_cmt.c

## Purpose
- Implements the SuperH/R-Car CMT family as a highly variant-aware timer driver that can supply both clockevents and clocksources from shared channel hardware.
- Handles single-channel and multi-channel devices, including cases where one channel must simultaneously support both roles.

## Important APIs and Data Structures
- `struct sh_cmt_info` describes each hardware flavor: channel mask, register widths, counter width, overflow semantics, and register-access callbacks.
- `struct sh_cmt_channel` stores per-channel MMIO pointers, match state, wrap-tracking state, flags for clocksource/clockevent/IRQ reprogramming, and embedded `clock_event_device` and `clocksource`.
- Core helper APIs are `sh_cmt_enable()`, `sh_cmt_get_counter()`, `sh_cmt_clock_event_program_verify()`, `sh_cmt_register_clocksource()`, and `sh_cmt_register_clockevent()`.

## Control Flow
- `sh_cmt_setup()` acquires model data, prepares and briefly enables the functional clock to determine rate, maps registers, allocates channel objects, and assigns the first channel to clockevents and the second to clocksource, or both roles to one channel when only one exists.
- Event programming is carefully race-aware: `__sh_cmt_set_next()` updates `next_match_value`, `sh_cmt_clock_event_program_verify()` repeatedly reprograms `CMCOR` until it is safe, and the IRQ handler uses `FLAG_REPROGRAM`/`FLAG_SKIPEVENT` to distinguish real events from wrap-reprogram races.
- Clocksource enable/disable and suspend/resume are on-demand and cooperate with runtime PM and generic power domains so the hardware only runs when some role needs it.

## Dependencies
- Depends on OF/platform model selection, runtime PM, generic PM domains, Linux clocks, IRQ registration, and SuperH early-platform support.
- Variant handling depends on register-width-specific callbacks and per-model channel-address calculations.

## Integration Points
- Registered as a platform driver with both legacy platform IDs and many Renesas DT compatibles, plus `sh_early_platform_init("earlytimer", ...)` for early SuperH boot.
- Exposes one `clock_event_device` and optionally one `clocksource` depending on available channels.
- Integrates with generic clocksource enable/disable hooks instead of assuming the source is always running.

## Risks
- The wrap-safe reprogramming logic is subtle and stateful; any regression in `FLAG_REPROGRAM`, `FLAG_SKIPEVENT`, or `total_cycles` handling can create lost or duplicated ticks.
- Different CMT models change not only counter width but also control register width and start/stop layout, which makes maintenance error-prone.
- Single-channel dual-role mode relies on synthetic total-cycle accumulation in interrupt context, which is more fragile than a dedicated free-running source channel.

## Test/Build Signals
- Build-time signals are the platform driver, large OF match table, legacy platform IDs, and `subsys_initcall()`.
- Runtime logs identify which channels were selected for clock events versus clock source and emit explicit errors for IRQ request or counter-clear failures.
- Presence of suspend/resume hooks on both the clocksource and clockevent sides is a strong hint that PM interactions are part of expected validation.
