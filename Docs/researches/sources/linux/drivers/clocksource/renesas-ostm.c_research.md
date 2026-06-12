# Research: sources/linux/drivers/clocksource/renesas-ostm.c

## Purpose
- Supports Renesas OSTM channels by using the first probed channel as a free-running clocksource/sched_clock and subsequent channels as clockevents.
- Leans on the generic `timer-of` helper to centralize base/clock/IRQ acquisition.

## Important APIs and Data Structures
- `system_clock` is the global marker and sched_clock backing pointer; its presence decides whether a newly probed channel becomes a source or an event device.
- `struct timer_of` is allocated per channel and carries the mapped base, clock, IRQ, and embedded `clock_event_device`.
- Uses `timer_of_init()`, `timer_of_base()`, `timer_of_rate()`, `timer_of_period()`, `clocksource_mmio_init()`, and `clockevents_config_and_register()`.

## Control Flow
- `ostm_init()` allocates `timer_of`, deasserts reset, sets `TIMER_OF_BASE` and `TIMER_OF_CLOCK`, and only adds `TIMER_OF_IRQ` if a source has already been established.
- The first successful probe calls `ostm_init_clksrc()` and `ostm_init_sched_clock()`, while later probes call `ostm_init_clkevt()` and request their interrupt through the `timer-of` machinery.
- Runtime event control is straightforward: periodic and one-shot states stop the timer, program `OSTM_CMP`/`OSTM_CTL`, start with `OSTM_TS`, and stop again in one-shot interrupt context.

## Dependencies
- Depends on the Linux clock, reset, interrupt, and sched_clock frameworks plus the `timer-of.h` helper.
- Adds a built-in platform-driver wrapper because some systems instantiate OSTM via platform probing rather than only through early timer declarations.

## Integration Points
- Bound through both `TIMER_OF_DECLARE(ostm, "renesas,ostm", ostm_init)` and `builtin_platform_driver_probe()`.
- Exposes one MMIO clocksource named after the DT full node name and one or more `clock_event_device` instances.
- The reset controller is explicitly asserted again on failure paths, which matters for SoCs that gate timer usability through reset state.

## Risks
- Role assignment depends entirely on probe order because `system_clock` is a global singleton.
- Once sched_clock is registered from the first channel there is no undo path, so failures after that point can leave partial global timer state.
- The same file handles both early-init and built-in platform-probe entry paths, which can be confusing if both are present in one platform configuration.

## Test/Build Signals
- Build-time signals are the combined `TIMER_OF_DECLARE()` and `builtin_platform_driver_probe()` registration paths.
- Runtime logs explicitly announce whether a node was selected for clocksource or clockevents.
- Reset-control errors, `timer_of_init()` failures, and IRQ setup failures are the primary negative signals.
