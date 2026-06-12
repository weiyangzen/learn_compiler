# Research: sources/linux/arch/mips/kernel/cevt-gt641xx.c

## Purpose
Provides a clockevent driver for the GT641xx timer 0 block, supporting periodic and one-shot operation through the generic clockevents framework.

## Important APIs/Data Structures
Important APIs are `gt641xx_set_base_clock`, `gt641xx_timer0_state`, `gt641xx_timer0_set_next_event`, `gt641xx_timer0_shutdown`, `gt641xx_timer0_set_oneshot`, `gt641xx_timer0_set_periodic`, and the `gt641xx_timer0_clockevent` descriptor.

## Control Flow
A base clock is supplied by platform code, the initcall programs the timer, registers the clockevent device, and requests the IRQ. Runtime callbacks take a spinlock, update control bits for periodic vs one-shot mode, load the counter, and let the interrupt handler invoke the event callback.

## Dependencies
Depends on GT64120 register helpers, the clockevents and IRQ frameworks, and an external platform path that provides the timer input clock via `gt641xx_set_base_clock()`.

## Integration Points
Integrated into boards using the GT641xx system controller, where it supplies the scheduler tick and timer events through a standard clockevent interface.

## Risks
The driver relies on a valid base clock being provided before the initcall runs. If that setup is missing or wrong, the backend may silently not register or will tick at the wrong rate.

## Test/Build Signals
Build signal is the `arch_initcall` registration under `CONFIG_CEVT_GT641XX`. Runtime evidence is correct timer interrupt cadence and event delivery on GT641xx-based platforms.
