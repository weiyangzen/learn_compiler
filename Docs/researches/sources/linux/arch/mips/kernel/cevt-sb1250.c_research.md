# Research: sources/linux/arch/mips/kernel/cevt-sb1250.c

## Purpose
Implements the SB1250 per-CPU clockevent backend using the Sibyte timer block and local interrupt mapper.

## Important APIs/Data Structures
Important functions are `sibyte_shutdown`, `sibyte_set_periodic`, `sibyte_next_event`, `sibyte_counter_handler`, and `sb1250_clockevent_init`, along with per-CPU clockevent/name storage.

## Control Flow
Initialization sets up a per-CPU clockevent for timer `K_INT_TIMER_0 + cpu`, programs bounds and callbacks, maps the interrupt to IP4, requests the IRQ, and unmasks it. Runtime callbacks load the hardware timer for periodic or one-shot use, while the handler acknowledges and dispatches the event.

## Dependencies
Depends on the clockevents and IRQ frameworks plus Sibyte SB1250 timer, interrupt-map, and MMIO register definitions.

## Integration Points
Integrated into the SB1250 platform time infrastructure as the per-CPU event source used for scheduler tick delivery.

## Risks
The code assumes a fixed 1 MHz timer clock and hard limits on the number of usable general-purpose timers. Misprogrammed routing or CPU numbering would break local timer interrupts.

## Test/Build Signals
Build signal is inclusion under `CONFIG_CEVT_SB1250`. Runtime evidence is correct per-CPU timer operation on SB1250-based systems.
