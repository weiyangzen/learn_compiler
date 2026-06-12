# Research: sources/linux/drivers/clocksource/timer-mp-csky.c

## Purpose
This file implements the C-SKY multi-processor private timer as a per-CPU oneshot clockevent source plus a shared counter-based clocksource/sched_clock.

## Important APIs/Data Structures
Per-CPU state lives in `DEFINE_PER_CPU(struct timer_of, csky_to)`, while a global `struct clocksource csky_clocksource` exposes the counter. Integration uses `request_percpu_irq()`, `timer_of_init()`, `clocksource_register_hz()`, `sched_clock_register()`, and `cpuhp_setup_state()`.

## Control Flow
`csky_mptimer_init()` maps the interrupt, requests it as a percpu IRQ, runs `timer_of_init()` once per possible CPU to acquire clock information, registers the clocksource, and installs CPU hotplug callbacks. On each CPU-start event, the private timer clockevent is configured and the percpu IRQ is enabled.

## Dependencies
The file depends on C-SKY register access instructions (`mfcr`/`mtcr`), OF IRQ parsing, CPU hotplug, and the generic timekeeping frameworks.

## Integration Points
It binds to `"csky,mptimer"` and assumes no MMIO mapping is needed because the timer is accessed through CPU control registers.

## Risks
Because there is no MMIO state, all correctness hinges on CPU register semantics and a shared IRQ number being valid per CPU. Failure partway through per-CPU `timer_of_init()` requires manual rollback, which the file handles only for already-initialized CPUs.

## Test/Build Signals
Signals include successful percpu IRQ request, hotplug-state installation, and a clocksource/sched_clock reading directly from `PTIM_CCVR`.
