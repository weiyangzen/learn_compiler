# Research: sources/linux/arch/mips/kernel/cevt-bcm1480.c

## Purpose
Implements the BCM1480 per-CPU clockevent device using the Sibyte general-purpose timers and BCM1480 interrupt-routing hardware.

## Important APIs/Data Structures
Important functions are `sibyte_set_periodic`, `sibyte_shutdown`, `sibyte_next_event`, `sibyte_counter_handler`, and `sb1480_clockevent_init`, plus the per-CPU `sibyte_hpt_clockevent` storage.

## Control Flow
Initialization allocates a per-CPU clockevent descriptor, programs its bounds and callbacks, maps the selected timer interrupt onto the local IP4 line, unmasks it, and requests the IRQ. Runtime operations stop or program the timer for periodic or one-shot use, and the handler acknowledges the timer before invoking the generic clockevent callback.

## Dependencies
Depends on the Linux clockevents and IRQ frameworks plus BCM1480/Sibyte MMIO register definitions, interrupt mask helpers, and `asm/time.h` timing constants.

## Integration Points
Integrated into Sibyte platform time init, per-CPU timer interrupt routing, and the generic clockevents core used by the scheduler tick and high-resolution timers.

## Risks
This backend assumes the timer runs at a fixed 1 MHz and that the interrupt routing registers are programmed correctly. Wrong CPU affinity or acknowledge behavior would break local timer delivery.

## Test/Build Signals
Build signal is successful inclusion under `CONFIG_CEVT_BCM1480`. Runtime evidence is working per-CPU timer interrupts and stable scheduler tick behavior on BCM1480 systems.
