# Research: sources/linux/drivers/net/fddi/skfp/hwt.c

## Purpose

`hwt.c` is the hardware timer driver for the SKFP board timer, identified in comments as an 82C54-based timer. It starts, stops, initializes, reads, restarts, and, for PCI builds, busy-waits against the adapter timer. The SMT timer package and interrupt path use this layer to schedule state-machine events.

## Important APIs/Data Structures

The public functions are:

- `hwt_start(struct s_smc *smc, u_long time)`: starts the hardware timer with a count in 16 microsecond units, clamped to `HWT_MAX`.
- `hwt_stop(struct s_smc *smc)`: stops the timer and clears timer IRQ state.
- `hwt_init(struct s_smc *smc)`: clears timer bookkeeping and calls `hwt_restart()`.
- `hwt_restart(struct s_smc *smc)`: currently implemented as `hwt_stop()`, so it clears a pending timer interrupt.
- `hwt_read(struct s_smc *smc)`: stops and reads elapsed time in 16 microsecond units.
- `hwt_quick_read(struct s_smc *smc)`: PCI-only helper that snapshots the current timer value in 80 ns units while preserving the programmed interval.
- `hwt_wait_time(struct s_smc *smc, u_long start, long int duration)`: PCI-only busy wait until a duration has elapsed.

The state fields live in `smc->hw`: `t_start`, `t_stop`, and `timer_activ`.

## Control Flow

`hwt_start()` clamps the requested interval, stores `t_start`, clears `t_stop`, converts the 16 microsecond unit into the board timer's 80 ns count by multiplying by 200, writes `B2_TI_INI`, starts the timer through `B2_TI_CRTL`, and marks the timer active.

`hwt_stop()` writes `TIM_STOP` and `TIM_CL_IRQ`, then clears `timer_activ`.

`hwt_read()` only acts if `timer_activ` is true. It stops the timer, reads `B2_TI_VAL`, scales it back by 200, and checks `GET_ISR()` for `IS_TIMINT`. If the remaining count appears greater than the start value, or if the timer IRQ bit is set, it treats the timer as expired and sets elapsed time to the original start. Otherwise it computes `t_start - remaining`.

`hwt_quick_read()` temporarily stops the timer, reads the current value, reloads that value, restarts the timer, and restores the interval register.

`hwt_wait_time()` checks for a running timer, then polls `hwt_quick_read()` while accounting for wraparound.

## Dependencies

The file includes `h/types.h`, `h/fddi.h`, and `h/smc.h`. It depends on:

- `ADDR(...)` to convert board register offsets to I/O addresses.
- `B2_TI_INI`, `B2_TI_CRTL`, `B2_TI_VAL`, `TIM_START`, `TIM_STOP`, `TIM_CL_IRQ`, `GET_ISR()`, and `IS_TIMINT` from board/hardware headers.
- The Linux I/O wrapper macros from `types.h`.
- `TRUE` and `FALSE` definitions from OS or common headers.

## Integration Points

The SMT timer subsystem uses this hardware timer as its low-level clock source. `queue.c` receives timer expirations through `timer_event()`, and state machines such as RMT and PCM schedule events with `smt_timer_start()`; those flows eventually depend on this hardware timer layer.

`fddi_isr()` in `hwmtm.c` handles `IS_TIMINT` by calling `timer_irq(smc)`, which is the likely integration point that reads/restarts this timer and queues expired SMT timer events.

## Risks

The timer unit conversion is easy to break. `hwt_start()` accepts 16 microsecond units but writes 80 ns hardware units. `hwt_quick_read()` returns raw 80 ns units, so callers must know which API they are using.

`hwt_read()` stops the timer as part of reading, so code that expects a non-destructive read must use the PCI-only quick path.

`hwt_wait_time()` is a busy wait and can spin for a long time if called with large durations or if the timer behaves unexpectedly. Its early-return check compares two consecutive quick reads and assumes equality means no running timer.

The maximum interval is clamped to 65000 16 microsecond ticks, roughly 1.04 seconds. Higher-level timers must chain or reschedule for longer delays.

## Test/Build Signals

Build signals include successful compilation with and without `PCI`, since `hwt_quick_read()` and `hwt_wait_time()` are conditional.

Runtime validation should verify timer interrupt generation, elapsed-time readings before and after expiration, wraparound handling, timer IRQ clearing, and stable operation when higher-level SMT timers rapidly start and stop.
