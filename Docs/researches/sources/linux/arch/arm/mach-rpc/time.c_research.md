# Research: sources/linux/arch/arm/mach-rpc/time.c

## Purpose
Implements the legacy RPC system timer and clocksource using IOC timer 0.

## Important APIs/Data Structures
- `ioc_timer_read()` is the clocksource read function that compensates for wrap/interrupt races.
- `ioctime_init()` programs the timer latch.
- `ioc_timer_interrupt()` updates `ioc_time` and calls `legacy_timer_tick(1)`.
- `ioc_timer_init()` registers the clocksource and requests `IRQ_TIMER0`.
- `ioctime_clocksource` is the exported clocksource description.

## Control Flow
Initialization sets the timer reload value from `RPC_CLOCK_FREQ`, registers the clocksource, then requests the timer IRQ. At runtime the interrupt accumulates elapsed ticks in `ioc_time`, while the clocksource read path latches the counter twice and inspects pending interrupt state to reconstruct a monotonic timestamp across wraparound windows.

## Dependencies
Depends on IOC register access, the legacy ARM timer tick path, clocksource registration, and IRQ setup.

## Integration Points
This is the machine timer backend referenced by the RPC machine descriptor in `riscpc.c`.

## Risks
The read path is race-aware and delicate. Removing the double-read/pending-bit logic would cause clocksource discontinuities around timer reload events.

## Test/Build Signals
Runtime signals are a working system tick, monotonic clocksource behavior, and successful IRQ request for `IRQ_TIMER0`.
