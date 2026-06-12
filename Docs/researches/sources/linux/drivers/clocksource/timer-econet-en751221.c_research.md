# Research: sources/linux/drivers/clocksource/timer-econet-en751221.c

## Purpose
- Implements the EcoNet EN751221 high-precision timer as a global clocksource plus per-CPU one-shot clockevents.
- Uses a hardware layout where each register block contains two timer channels, so block mapping scales with CPU count.

## Important APIs and Data Structures
- Global `econet_timer` stores one MMIO base pointer per timer block and the discovered timer frequency.
- `econet_timer_pcpu` is a per-CPU array of `clock_event_device` instances whose `cpumask` points at the owning CPU.
- Important helpers are `reg_ctl()`, `reg_compare()`, `reg_count()`, `cevt_interrupt()`, and `cevt_init_cpu()`.

## Control Flow
- `timer_init()` gets the timer clock, maps enough MMIO blocks for `num_possible_cpus()`, registers timer 0 as a 32-bit up-counting MMIO clocksource, initializes the percpu event descriptors, and calls `cevt_init()`.
- `cevt_init()` parses the shared IRQ, requests it as a percpu interrupt, fills each per-CPU clockevent descriptor, initializes the count/compare registers, and installs a CPU hotplug startup callback.
- On CPU online, `cevt_init_cpu()` enables the hardware channel, enables the percpu IRQ, and only then registers the clockevent device with the calculated frequency bounds.

## Dependencies
- Depends on OF address/IRQ/clock helpers, percpu IRQ support, CPU hotplug, and the generic MMIO clocksource helper.
- Hardware addressing depends on `NR_CPUS` and `num_possible_cpus()`, so platform CPU topology directly affects how many register windows must exist.

## Integration Points
- Bound through `TIMER_OF_DECLARE(econet_timer_hpt, "econet,en751221-timer", timer_init)`.
- Exposes one clocksource read from timer 0, a sched_clock reader using the same timer, and percpu one-shot clockevents for each CPU.

## Risks
- Timer block count is derived from CPU topology; if firmware exposes fewer MMIO ranges than CPUs imply, bring-up fails.
- The event path uses a hard-coded minimum delta and rechecks pending status to filter spurious shared-percpu interrupts.
- The driver assumes timer 0 can always serve as the global clocksource regardless of which CPU owns which event channel.

## Test/Build Signals
- Build-time signal is the `TIMER_OF_DECLARE()` path and use of `CPUHP_AP_ONLINE_DYN`.
- Runtime diagnostics report clock lookup errors, MMIO mapping failures, shared IRQ setup failures, and a final frequency banner on success.
- A good SMP boot should show each CPU registering a clockevent during the hotplug callback rather than all at once in early init.
