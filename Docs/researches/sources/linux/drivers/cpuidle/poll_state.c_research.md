# Research: sources/linux/drivers/cpuidle/poll_state.c

## Purpose
Defines and initializes the generic polling idle state used as cpuidle state 0 by many drivers.

## Important APIs/Data Structures
- `poll_idle()`: state-entry callback for the polling state.
- `cpuidle_poll_state_init()`: exported helper that populates `drv->states[0]`.
- `POLL_IDLE_RELAX_COUNT`: throttles how often the poll loop checks elapsed time.

## Control Flow
`cpuidle_poll_state_init()` fills state 0 with zero-latency/zero-residency metadata, `CPUIDLE_FLAG_POLLING`, and the `poll_idle()` callback. At runtime, `poll_idle()` enables IRQs, marks the current task as polling, spins with `cpu_relax()` until reschedule is needed or the computed poll-time limit expires, records `dev->poll_time_limit`, then disables IRQs again and clears the polling flag.

## Dependencies
Depends on cpuidle core support for `cpuidle_poll_time()`, scheduler polling helpers, IRQ helpers, and per-device accounting fields.

## Integration Points
Called by cpuidle driver-registration paths to guarantee a valid shallow state 0. Governors such as haltpoll and ladder explicitly interpret state 0 as polling.

## Risks
Busy polling burns CPU time by design. Incorrect poll-time tuning in the core or governors can increase latency or power consumption. The callback also assumes the cpuidle core will handle broader IRQ/RCU accounting around it.

## Test/Build Signals
Exports `cpuidle_poll_state_init()` as a GPL symbol. Validation should include governors that rely on `poll_time_limit` and workloads where polling should time out into deeper states.
