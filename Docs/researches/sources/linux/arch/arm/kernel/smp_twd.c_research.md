# Research: sources/linux/arch/arm/kernel/smp_twd.c

## Purpose
This file implements support for the ARM per-CPU local timer/watchdog block (TWD) as a clockevent device on SMP systems.

## Important APIs/data structures
- Clockevent state hooks: `twd_shutdown()`, `twd_set_oneshot()`, `twd_set_periodic()`, `twd_set_next_event()`.
- IRQ handling: `twd_handler()`, `twd_timer_ack()`.
- Setup and lifecycle: `twd_timer_setup()`, `twd_timer_starting_cpu()`, `twd_timer_dying_cpu()`, `twd_local_timer_common_register()`, `twd_local_timer_of_register()`.
- Clock-rate support: `twd_get_clock()`, `twd_calibrate_rate()`, `twd_rate_change()`.
- Globals: `twd_base`, `twd_clk`, `twd_timer_rate`, `twd_evt`, `twd_ppi`.

## Control flow
Registration allocates per-CPU clockevent state, requests the TWD percpu IRQ, registers CPU hotplug callbacks, acquires the timer clock, and either sets up the boot CPU immediately or defers initial setup until `late_time_init` when calibration requires jiffies.

Per-CPU setup initializes the local timer block, configures periodic/oneshot hooks, registers the clockevent device, and enables the PPI. If the timer clock changes later, a clk notifier broadcasts `twd_update_frequency()` so each CPU updates its clockevent frequency.

Interrupt handling acknowledges the local interrupt and dispatches to the clockevent event handler.

## Dependencies
- Clock framework, clockevents, CPU hotplug, OF IRQ/address helpers.
- ARM TWD register definitions from `<asm/smp_twd.h>`.

## Integration points
- Provides local per-CPU tick events on ARM platforms with a TWD block.
- Hooks into generic clockevent and CPUHP frameworks.

## Risks
- Wrong timer rate or calibration breaks scheduling and timekeeping behavior on affected CPUs.
- Per-CPU timer setup has to tolerate repeated online/offline cycles.
- Misconfigured DT IRQ/base resources prevent local timer interrupts.

## Test/build signals
- DT compatibility strings `arm,cortex-a9-twd-timer`, `arm,cortex-a5-twd-timer`, and `arm,arm11mp-twd-timer` are the binding signals.
- Runtime validation includes periodic/oneshot tick behavior, CPU hotplug resilience, and correct operation across CPU frequency changes.
