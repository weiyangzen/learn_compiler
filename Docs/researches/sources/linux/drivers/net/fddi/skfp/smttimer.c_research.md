# Research: sources/linux/drivers/net/fddi/skfp/smttimer.c

## Purpose

This file implements the SMT timer queue used by the FDDI state machines. It maintains a delta-encoded software timer list on top of the hardware timer abstraction and dispatches expired timer tokens into the event system.

## Important APIs/Data Structures

- `smt_timer_init` clears the queue, initializes the fast timer slot, and initializes the hardware timer layer.
- `smt_timer_start` inserts a `struct smt_timer` into the delta queue and arms the hardware timer.
- `smt_timer_stop` removes an active timer and repairs downstream deltas.
- `smt_timer_done` is called when the hardware timer expires and dispatches expired entries.
- `smt_force_irq` schedules the fast SMT event using `smc->t.st_fast`.

## Control Flow

- Times are supplied in microseconds and converted to 16 microsecond hardware ticks, with a minimum of one tick.
- Starting a timer first stops any existing instance, then either becomes the head of an empty queue or corrects elapsed time via `timer_done(smc, 0)` before insertion.
- The queue stores relative deltas; inserting before another timer subtracts the new timer's delta from the next timer.
- `timer_done` reads elapsed hardware time, peels off all expired timers, detaches them from the queue, calls `timer_event` for each token, and restarts hardware timing for the next queued entry when requested.

## Dependencies

- Core timer and event structures from `h/types.h`, `h/fddi.h`, and `h/smc.h`.
- Hardware timer functions `hwt_init`, `hwt_start`, `hwt_stop`, and `hwt_read`.
- Event dispatch through `timer_event` and `EV_TOKEN(EVENT_SMT, SM_FAST)`.

## Integration Points

- `smtinit.c` initializes the package before SMT/PCM/ECM/CFM/RMT state machines start scheduling timers.
- `smt.c` uses the package for the recurring SMT task and fast SMT event.
- Other state-machine modules use `struct smt_timer` tokens to drive timeouts without implementing their own timing wheel.
- `skfddi.c` supplies the OS time base through `smt_get_time`, but this file uses the adapter hardware timer for expiry deltas.

## Risks

- Delta-queue corruption would fire timers too early, too late, or in the wrong order; removal must correctly merge deltas.
- `timer_done(smc, 0)` during insertion mutates queue state without dispatch restart, so callers rely on this internal correction being exact.
- Timer callbacks can schedule new timers, so active flags and detached list handling must prevent reuse confusion.
- The microsecond-to-16us conversion truncates values and forces a minimum tick; callers needing precise short delays must account for this.

## Test/Build Signals

- Build signal: hardware timer and event functions must be present in the SKFP hardware/state-machine objects.
- Runtime signal: SMT periodic one-second events, PCM/ECM/RMT timeouts, and `smt_force_irq` should continue firing after repeated start/stop operations.
- Stress signal: starting, stopping, and restarting several timers with different expirations should preserve ordering and prevent stale active flags.
- Failure signal: state machines stuck waiting on timeouts, repeated immediate timer events, or hardware timer not being stopped for an empty queue implicate this file.
