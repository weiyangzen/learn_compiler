# Research: sources/linux/drivers/clocksource/mips-gic-timer.c

## Purpose
- Implements the MIPS GIC counter/compare block as a clocksource, per-CPU one-shot clockevent, and conditional sched_clock source.
- Handles both 64-bit and emulated 2x32-bit counter reads, plus multicluster redirection quirks.

## Important APIs and Data Structures
- Global state includes `gic_frequency`, `gic_count_width`, `gic_timer_irq`, and `gic_clock_unstable`.
- The per-CPU `gic_clockevent_device` instances are configured dynamically during CPU online.
- Important interfaces are the MIPS GIC/MMIO helpers (`read_gic_counter*`, `write_gic_vl_compare`, `read_gic_redir_counter*`), `clocksource_register_hz()`, `request_percpu_irq()`, and clock-rate notifiers.

## Control Flow
- `gic_clocksource_of_init()` validates the DT placement under a GIC node, acquires the frequency from a clock or `clock-frequency`, parses the IRQ, and registers the clocksource.
- It then installs the percpu clockevent path with `gic_clockevent_init()` and optionally a clock notifier so later clock-rate changes update clockevents and mark the clocksource unstable.
- Sched_clock registration is gated on stable-frequency conditions and disabled for multicluster systems because the redirected read path cannot support VDSO/sched_clock requirements cleanly.

## Dependencies
- Depends heavily on MIPS CPS/CM/GIC architecture helpers and optional CPU frequency support.
- Uses OF clock/IRQ helpers, percpu IRQs, CPU hotplug, sched_clock, and the generic clocksource/clockevent frameworks.

## Integration Points
- Bound through `TIMER_OF_DECLARE(mips_gic_timer, "mti,gic-timer", gic_clocksource_of_init)`.
- Integrates with CPU hotplug via `CPUHP_AP_MIPS_GIC_TIMER_STARTING`.
- Exposes `VDSO_CLOCKMODE_GIC` when the topology and stability rules allow it.

## Risks
- CPU frequency changes can invalidate timekeeping assumptions; the file explicitly marks the clocksource unstable when the reference clock changes.
- Multicluster mode falls back to redirected reads and disables VDSO support, which is a correctness tradeoff for topology complexity.
- Counter width is discovered from hardware config bits; a wrong interpretation would corrupt masking and wrap behavior.

## Test/Build Signals
- Build-time signal is the `TIMER_OF_DECLARE()` path plus optional `CONFIG_CPU_FREQ` behavior.
- Runtime warnings are emitted for missing DT definitions, clock enable failures, IRQ setup failures, and notifier registration issues.
- The code contains explicit rating logic, which is a useful boot-time signal for whether the platform is considered frequency-stable.
