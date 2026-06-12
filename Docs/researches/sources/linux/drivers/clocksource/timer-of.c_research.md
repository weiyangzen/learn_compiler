# Research: sources/linux/drivers/clocksource/timer-of.c

## Purpose
This helper file centralizes common early-boot timer resource acquisition from device tree for drivers that need MMIO base mapping, clock enabling, and IRQ request logic.

## Important APIs/Data Structures
It operates on `struct timer_of`, `struct of_timer_base`, `struct of_timer_clk`, and `struct of_timer_irq` from `timer-of.h`. The public APIs are `timer_of_init()` and `timer_of_cleanup()`.

## Control Flow
`timer_of_init()` walks the requested flag set in order: base mapping, clock acquisition/enabling/rate capture, and IRQ lookup/request. If any step fails, it unwinds only the resources already acquired; `timer_of_cleanup()` provides the same teardown logic for caller-side rollback.

## Dependencies
The file depends on OF MMIO/IRQ helpers, the clock framework, and the clockevent structure embedded in `timer_of`.

## Integration Points
Many DT timer drivers in this subset use `timer_of_init()` as their resource front-end, then specialize only the hardware programming and framework registration.

## Risks
This helper requests IRQs early and uses the embedded `clock_event_device` as the IRQ cookie, so callers must finish initializing that structure consistently. It also assumes the resource lifetime is effectively boot-long unless the caller explicitly invokes cleanup on failure.

## Test/Build Signals
The main build signal is that all `timer_of` consumers link against the exported init/cleanup functions. Runtime signals are resource-specific error messages for failed clock, map, or IRQ acquisition.
