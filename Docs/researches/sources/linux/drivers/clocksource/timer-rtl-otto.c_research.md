# Research: sources/linux/drivers/clocksource/timer-rtl-otto.c

## Purpose
This driver uses multiple Realtek Otto timers as per-CPU clockevent generators and reserves the next timer as a stable 28-bit clocksource/sched_clock.

## Important APIs/Data Structures
Per-CPU state lives in `DEFINE_PER_CPU(struct timer_of, rttm_to)`, while `struct rttm_cs` combines a `timer_of` wrapper with the clocksource. Framework hooks include `timer_of_init()`, `clocksource_register_hz()`, `sched_clock_register()`, `clockevents_config_and_register()`, `cpuhp_setup_state()`, and `TIMER_OF_DECLARE()`.

## Control Flow
`rttm_probe()` iterates over possible CPUs, initializing one hardware timer per CPU for the event path, then initializes the next timer index as the clocksource. CPU hotplug finishing work binds IRQ affinity, registers each per-CPU clockevent, and enables the interrupt; event programming uses a bounce-restart workaround to avoid a documented near-expiry restart hazard.

## Dependencies
The file depends on `timer-of`, percpu IRQ support, CPU hotplug, IRQ affinity, jiffies-independent clocksource registration, and generic timekeeping.

## Integration Points
It binds to `"realtek,otto-timer"` and assumes the DT node describes at least `num_possible_cpus() + 1` timer channels.

## Risks
The restart workaround in `rttm_bounce_timer()` indicates hardware timing quirks near expiry, so small deltas are sensitive. The clocksource width is only 28 bits, and the design depends heavily on enough timer channels existing for all CPUs plus one extra source channel.

## Test/Build Signals
Signals include successful per-CPU `timer_of_init()`, hotplug state installation, clocksource registration at `RTTM_TICKS_PER_SEC`, and reliable interrupt delivery after the bounce workaround.
