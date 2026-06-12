# Research: sources/linux/drivers/clocksource/jcore-pit.c

## Purpose
- Provides J-Core PIT support as a global nanosecond-based clocksource/sched_clock plus per-CPU periodic and one-shot clockevents.
- Encodes a hardware-specific programmable interrupt mapping model that differs from more fixed timer blocks.

## Important APIs and Data Structures
- `struct jcore_pit` holds the per-CPU timer base, precomputed periodic delta, encoded enable value, and `clock_event_device`.
- Global state is `jcore_pit_base` for the timebase registers and `jcore_pit_percpu` for per-CPU timer instances.
- Uses `clocksource_mmio_init()`, `sched_clock_register()`, `request_percpu_irq()`, and `cpuhp_setup_state()`.

## Control Flow
- `jcore_pit_init()` maps the base registers, registers a clocksource using the nanosecond read path, installs sched_clock, allocates per-CPU state, and requests one percpu IRQ.
- It computes the PIT enable bitfield from the actual mapped hardware IRQ, then maps each present CPU's PIT registers and pre-fills the clockevent methods.
- CPU hotplug startup in `jcore_pit_local_init()` derives the frequency from `REG_BUSPD`, registers the clockevent, and enables the percpu IRQ; the interrupt handler disables one-shot timers before calling the event handler.

## Dependencies
- Depends on OF address/IRQ parsing, per-CPU allocation, percpu IRQ support, CPU hotplug, and the generic MMIO clocksource helper.
- The clocksource frequency is hard-coded as `NSEC_PER_SEC` because the hardware exposes a seconds+nsecs timebase rather than raw timer ticks.

## Integration Points
- Bound through `TIMER_OF_DECLARE(jcore_pit, "jcore,pit", jcore_pit_init)`.
- Integrates with CPU hotplug using `CPUHP_AP_JCORE_TIMER_STARTING`.
- Exposes one clocksource and one per-CPU clockevent device named `jcore_pit`.

## Risks
- Partial failure while mapping per-CPU timer windows only logs and continues, so some CPUs can end up without a usable event timer.
- The unusual PIT IRQ encoding logic is board-specific and easy to break if the interrupt controller behavior changes.
- Cleanup paths are minimal once registration begins, which is common for early timer code but increases bring-up fragility.

## Test/Build Signals
- Build-time signal is the single early-init `TIMER_OF_DECLARE()` path.
- Runtime logs print CPU-local init/teardown and major registration failures, making boot logs the primary validation surface.
- Successful operation should show both a registered MMIO clocksource and CPU hotplug callbacks activating percpu interrupts.
