# Research: sources/linux/arch/arm/plat-orion/include/plat/time.h

## Purpose
This header exposes the shared Orion timer initialization API used by mach-specific platform code.

## Important APIs/data structures
- `orion_time_set_base(void __iomem *timer_base)` stores the timer MMIO base used later by the timer logic.
- `orion_time_init(void __iomem *bridge_base, u32 bridge_timer1_clr_mask, unsigned int irq, unsigned int tclk)` initializes the clocksource, clockevent, sched_clock, and delay timer.

## Control flow
- The interface implies a two-step setup:
  1. set the timer block base with `orion_time_set_base`
  2. finish initialization with `orion_time_init` once bridge registers, timer IRQ, and TCLK are known
- The split matters because the implementation uses the timer base in multiple paths and needs it available before final registration.

## Dependencies
- Depends on kernel MMIO types and fixed-width integers.
- Implemented in `time.c`.

## Integration points
- Board or SoC init code is expected to call these functions during early time initialization.
- `orion_time_init` bridges platform register details to the generic kernel clocksource, clockevent, delay, and sched_clock frameworks.

## Risks
- The API relies on call ordering; invoking `orion_time_init` before a valid `orion_time_set_base` would leave the implementation with an unset timer MMIO pointer.
- The `bridge_timer1_clr_mask` parameter is hardware-specific and easy to mis-specify because it is just a raw bitmask.

## Test/build signals
- Build confidence comes from successful inclusion by `time.c` and callers.
- Runtime validation should check:
  - Timer0 free-running clocksource behavior
  - Timer1 interrupt delivery for periodic and oneshot modes
  - monotonic sched_clock progression
