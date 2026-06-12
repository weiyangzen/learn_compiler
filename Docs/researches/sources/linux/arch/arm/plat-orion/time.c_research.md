# Research: sources/linux/arch/arm/plat-orion/time.c

## Purpose
This file implements shared Orion timer support. It uses timer 0 as a free-running clocksource and sched_clock source, and timer 1 as the interrupt-driven clockevent device.

## Important APIs/data structures
- Public entry points:
  - `orion_time_set_base`
  - `orion_time_init`
- Static SoC state:
  - `bridge_base`
  - `bridge_timer1_clr_mask`
  - `timer_base`
  - `ticks_per_jiffy`
- Timekeeping structures:
  - `struct clock_event_device orion_clkevt`
  - `struct delay_timer orion_delay_timer`
- Clockevent callbacks:
  - `orion_clkevt_next_event`
  - `orion_clkevt_shutdown`
  - `orion_clkevt_set_periodic`
- IRQ handler: `orion_timer_interrupt`

## Control flow
- Initialization sequence in `orion_time_init`:
  1. store bridge-specific state
  2. compute `ticks_per_jiffy` from `tclk`
  3. register a delay timer for busy-wait loops
  4. register `orion_read_sched_clock` as a 32-bit sched_clock source
  5. program timer 0 as a free-running down-counter with reload
  6. register timer 0 as an MMIO clocksource
  7. request the timer IRQ for timer 1
  8. configure and register the clockevent device
- Runtime clockevent flow:
  - oneshot mode uses `orion_clkevt_next_event` to clear pending interrupt state, unmask timer1 interrupt, load the delta, and enable timer1 without reload
  - periodic mode loads `ticks_per_jiffy - 1`, enables reload, unmasks the interrupt, and starts timer1
  - shutdown disables timer1, masks the bridge interrupt, and acknowledges any pending event
- The IRQ handler acknowledges the interrupt in bridge registers before invoking the clockevent core callback.

## Dependencies
- Depends on Linux timer, clockchips, interrupt, sched_clock, and delay infrastructure.
- Uses declarations from `plat/time.h`.
- Uses `clocksource_mmio_init`, `clockevents_config_and_register`, `sched_clock_register`, and `register_current_timer_delay`.

## Integration points
- This file is the implementation behind `include/plat/time.h`.
- Platform code must provide the timer base, bridge base, timer1 clear mask, IRQ number, and TCLK frequency.
- It integrates Orion hardware with four generic kernel timing facilities:
  - sched_clock
  - clocksource
  - clockevent
  - delay timer

## Risks
- The implementation depends on `timer_base` having been set before `orion_time_init`; the API does not enforce that ordering.
- Timer registers are down-counters read with bitwise inversion, so misuse by callers or later maintainers can lead to confusing wrap semantics.
- Requesting the IRQ logs an error on failure but continues, which could leave clockevent registration present without a functioning interrupt path.
- Timer and bridge register programming is done with raw register accesses and no retry logic, so platform misconfiguration fails at runtime.

## Test/build signals
- Build confidence comes from successful linkage with the generic timekeeping subsystems.
- Runtime validation should cover:
  - monotonic sched_clock progression
  - clocksource registration and stable time reads
  - periodic tick interrupts
  - oneshot event scheduling and shutdown behavior
- IRQ request failure is explicitly logged, making boot logs an important bring-up signal for this file.
