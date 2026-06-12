# Research: sources/linux/drivers/clocksource/timer-armada-370-xp.c

## Purpose
- Implements Marvell Armada 370/375/XP timers with a global timer used as a free-running clocksource and a local timer used as a per-CPU clockevent.
- Handles SoC-specific frequency-stability differences, especially around the optional fixed 25 MHz timer clock.

## Important APIs and Data Structures
- Global state includes `timer_base`, `local_base`, `timer_clk`, `timer25Mhz`, `enable_mask`, `ticks_per_jiffy`, and the percpu `armada_370_xp_evt`.
- Core helpers are `armada_370_xp_timer_common_init()`, `armada_370_xp_timer_starting_cpu()`, and the syscore suspend/resume callbacks.
- Uses `clocksource_mmio_init()`, `sched_clock_register()`, `request_percpu_irq()`, `cpuhp_setup_state()`, and `register_current_timer_delay()`.

## Control Flow
- SoC-specific init functions fetch either a fixed 25 MHz clock or a divided functional clock, then call `armada_370_xp_timer_common_init()`.
- Common init maps the global and local timer windows, configures divider and 25 MHz selection bits, initializes timer 0 as the free-running source, registers delay and sched_clock support, and registers an MMIO down-count clocksource.
- It then allocates percpu clockevent devices, requests the percpu IRQ, and installs CPU hotplug callbacks that configure each CPU's local timer channel.

## Dependencies
- Depends on OF clock/address/IRQ helpers, percpu IRQ support, CPU hotplug, syscore suspend/resume, and the generic MMIO clocksource helper.
- Also depends on `atomic_io_modify()` semantics for register updates shared with other firmware or CPUs.

## Integration Points
- Bound through three `TIMER_OF_DECLARE()` entries for Armada XP, Armada 375, and Armada 370.
- Integrates with the delay-loop framework, sched_clock, and syscore PM in addition to generic timekeeping.
- Exposes a clocksource named `armada_370_xp_clocksource` and a percpu periodic/one-shot clockevent.

## Risks
- Clock correctness depends on using the stable fixed clock where required; the file comments explicitly call out cpufreq instability on some parts.
- Global and local timer windows share similar register layouts, so programming the wrong base would be a silent but severe bug.
- Late failure cleanup after source registration is minimal, which is normal for early timer code but still a platform bring-up risk.

## Test/Build Signals
- Build-time signals are the three `TIMER_OF_DECLARE()` hooks and the registered syscore operations.
- Runtime diagnostics cover mapping and percpu IRQ setup failures.
- Successful SMP operation should show the `CPUHP_AP_ARMADA_TIMER_STARTING` path enabling local timers on each CPU.
