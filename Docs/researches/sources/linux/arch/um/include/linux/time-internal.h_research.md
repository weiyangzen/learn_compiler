# Research: sources/linux/arch/um/include/linux/time-internal.h

## Purpose
- Declares UML timer and time-travel event infrastructure, including the optional externally-driven simulation-time hooks.

## Important APIs/Data Structures
- Key types include declared structs `time_travel_event`.
- Primary callable surface includes `time_travel_set_event_fn`, `time_travel_propagate_time`, `time_travel_wait_readable`, `time_travel_sleep`, `__time_travel_propagate_time`, `__time_travel_wait_readable`, `time_travel_add_irq_event`, `time_travel_add_event_rel`.
- Important constants/macros include `TIMER_MULTIPLIER`, `TIMER_MIN_DELTA`, `time_travel_set_event_fn`, `time_travel_add_event_rel`, `time_travel_del_event`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `time_travel_set_event_fn`, `time_travel_propagate_time`, `time_travel_wait_readable`, `time_travel_sleep`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `linux/list.h`, `asm/bug.h`, `shared/timetravel.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `linux/list.h`, `asm/bug.h`, `shared/timetravel.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.

## Integration Points
- Integration is mostly via normal inclusion and direct callers.

## Risks
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
