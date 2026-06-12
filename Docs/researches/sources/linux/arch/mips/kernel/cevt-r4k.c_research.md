# Research: sources/linux/arch/mips/kernel/cevt-r4k.c

## Purpose
Implements the generic MIPS CP0 Count/Compare clockevent backend, including min-delta calibration, compare-interrupt usability checks, shared perf/timer interrupt handling, and cpufreq notifier integration.

## Important APIs/Data Structures
Important functions are `mips_next_event`, `calculate_min_delta`, `c0_compare_interrupt`, `c0_compare_int_usable`, `get_c0_compare_int`, `r4k_clockevent_init`, and the cpufreq notifier pieces. Important state includes per-CPU `mips_clockevent_device` and `cp0_timer_irq_installed`.

## Control Flow
Initialization verifies counter availability and that compare interrupts can be reliably observed, calibrates a safe minimum delta, configures and registers a per-CPU oneshot clockevent, and requests the compare IRQ once. At runtime the interrupt handler arbitrates with perf-overflow sharing, clears the compare condition, and forwards the event into the generic clockevents callback.

## Dependencies
Depends on CP0 timer accessors, the clockevents and IRQ frameworks, optional cpufreq infrastructure, perf IRQ handling, and timing globals such as `mips_hpt_frequency`.

## Integration Points
This is the default timer-event backend for many MIPS systems and plugs directly into the scheduler tick, hrtimer infrastructure, and platform IRQ wiring through `get_c0_compare_int()`.

## Risks
Timer correctness hinges on subtle CP0 behavior, virtualization overhead, and interrupt routing. A bad min-delta or unusable compare interrupt check yields lost ticks or spurious timer failures that can destabilize the whole kernel.

## Test/Build Signals
Build signal is inclusion under `CONFIG_CEVT_R4K`. Runtime confidence comes from reliable local timer interrupts, sensible min-delta debug output, and correct behavior across SMP, virtualization, and cpufreq transitions.
