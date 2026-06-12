# Research: sources/linux/drivers/clocksource/arm_arch_timer_mmio.c

## Purpose
Clocksource and clockevent driver for `arm_arch_timer_mmio` timer hardware. It registers a free-running counter for timekeeping and interrupt-driven event callbacks for the kernel tick path.

## Important APIs/Data Structures
- functions: arch_timer_mmio_write, arch_timer_mmio_read, arch_counter_mmio_get_cnt, arch_mmio_counter_read, arch_timer_mmio_shutdown, arch_timer_mmio_set_next_event, arch_timer_mmio_handler, arch_timer_mmio_setup, arch_timer_mmio_frame_register, of_populate_gt_block
- data structures: arch_timer, clock_event_device, clocksource, arch_timer_mem, arch_timer_mem_frame, device_node, resource, platform_driver
- enums: arch_timer_access, arch_timer_reg
- static tables/arrays: arch_timer_mmio_of_table
- macros/constants: pr_fmt, CNTTIDR, CNTTIDR_VIRT, CNTACR, CNTACR_RPCT, CNTACR_RVCT, CNTACR_RFRQ, CNTACR_RVOFF, CNTACR_RWVT, CNTACR_RWPT
- timekeeping surface: `struct clocksource` instances expose a stable counter reader to the generic clocksource core.
- event surface: `struct clock_event_device` callbacks provide shutdown, periodic, one-shot, and next-event programming hooks for the generic tick framework.

## Control Flow
Entry into the file is usually via registration hooks such as arch_timer_mmio_drv, arch_timer_mmio_acpi_drv. The implementation then revolves around arch_timer_mmio_write, arch_timer_mmio_read, arch_counter_mmio_get_cnt, arch_mmio_counter_read, arch_timer_mmio_shutdown, arch_timer_mmio_set_next_event. Probe-style drivers first acquire MMIO, clocks, IRQs, or firmware metadata, then populate framework structures and register them with the core subsystem. Clocksource drivers generally finish by wiring a counter read callback into the generic timekeeping core so sched_clock or clocksource users can consume it. Clockevent-capable drivers additionally connect interrupt handlers and per-CPU or global next-event programming callbacks to the tick framework. Most state transitions are explicit MMIO or firmware transactions, so enable, disable, and reprogram paths are register-driven rather than abstracted through high-level helpers.

## Dependencies
- include dependencies: <linux/clockchips.h>, <linux/interrupt.h>, <linux/io-64-nonatomic-lo-hi.h>, <linux/of_irq.h>, <linux/of_address.h>, <linux/platform_device.h>, <clocksource/arm_arch_timer.h>
- depends on the generic clocksource core for registering free-running counters and sched_clock readers
- depends on the generic clockevents/tick framework for one-shot or periodic interrupt delivery
- depends on devicetree matching and early timer declaration macros for discovery on non-ACPI systems
- depends on Linux interrupt management because timer devices must acknowledge and rearm hardware from IRQ context

## Integration Points
- init and registration hooks: arch_timer_mmio_drv, arch_timer_mmio_acpi_drv
- integrates with the platform bus, so device instantiation is delegated to DT or ACPI match tables
- integrates with the tick framework by supplying interrupt-driven clockevent callbacks

## Risks
- Timer and clocksource code sits on the timekeeping fast path; wrong counter width assumptions, missed IRQ acknowledgements, or bad suspend handling can corrupt scheduler time, break tick delivery, or hang boot/resume.
- Register ordering matters. Small changes to read/modify/write sequences can leave counters, compare registers, or clock gates in partially programmed states.

## Test/Build Signals
- Probe success is a key runtime signal: the platform device should bind, map its resources, and register its clock or timer hooks without deferral loops or resource errors.
- Clockevent verification comes from functioning tick interrupts, correct next-event wakeups, and CPU hotplug or suspend/resume tests that do not lose local timers.
