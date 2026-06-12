# Research: sources/linux/drivers/clocksource/bcm_kona_timer.c

## Purpose
Clockevent-oriented timer driver for `bcm_kona_timer` hardware. It focuses on programming interrupts for periodic or one-shot tick delivery.

## Important APIs/Data Structures
- functions: kona_timer_disable_and_clear, kona_timer_get_counter, kona_timer_set_next_event, kona_timer_shutdown, kona_timer_clockevents_init, kona_timer_interrupt, kona_timer_init
- data structures: kona_bcm_timers, clock_event_device, clk
- macros/constants: KONA_GPTIMER_STCS_OFFSET, KONA_GPTIMER_STCLO_OFFSET, KONA_GPTIMER_STCHI_OFFSET, KONA_GPTIMER_STCM0_OFFSET, KONA_GPTIMER_STCS_TIMER_MATCH_SHIFT, KONA_GPTIMER_STCS_COMPARE_ENABLE_SHIFT
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
Entry into the file is usually via registration hooks such as brcm_kona, "brcm,kona-timer", kona_timer_init, bcm_kona, "bcm,kona-timer", kona_timer_init. The implementation then revolves around kona_timer_disable_and_clear, kona_timer_get_counter, kona_timer_set_next_event, kona_timer_shutdown, kona_timer_clockevents_init, kona_timer_interrupt. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework. Most state transitions are explicit MMIO or firmware transactions, so enable, disable, and reprogram paths are register-driven rather than abstracted through high-level helpers.

## Dependencies
- include dependencies: <linux/init.h>, <linux/irq.h>, <linux/interrupt.h>, <linux/jiffies.h>, <linux/clockchips.h>, <linux/types.h>, <linux/clk.h>, <linux/io.h>, <linux/of.h>, <linux/of_address.h>, <linux/of_irq.h>
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on devicetree matching and early timer declaration macros for discovery on non-ACPI systems
- depends on Linux interrupt management because timer devices must acknowledge and rearm hardware from IRQ context

## Integration Points
- init and registration hooks: brcm_kona, "brcm,kona-timer", kona_timer_init, bcm_kona, "bcm,kona-timer", kona_timer_init
- integrates with early timer bring-up, allowing the driver to register before the normal platform-driver probe phase
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.
- Register ordering matters. Small changes to read/modify/write sequences can leave counters, compare registers, or clock gates in partially programmed states.

## Test/Build Signals
- Early-boot timer registration is a useful signal because failure tends to surface immediately as missing clockevent devices, fallback timers, or boot-time warnings.
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
