# Research: sources/linux/arch/mips/kernel/perf_event_mipsxx.c

## Purpose
This file implements the MIPS hardware PMU backend for Linux `perf`. It maps generic, cache, and raw perf events onto MIPS performance counters, manages counter allocation per CPU, handles overflow interrupts, and registers the architecture PMU during early boot.

## Important APIs/data structures
- `struct cpu_hw_events`: per-CPU event slots, used-mask bitmap, and saved control words.
- `struct mips_perf_event`: MIPS event descriptor with event id, counter mask, and MT range classification.
- `struct mips_pmu`: runtime PMU descriptor with counter width, irq, read/write callbacks, and event maps.
- Core entry points: `mipspmu_event_init`, `mipspmu_add`, `mipspmu_del`, `mipspmu_start`, `mipspmu_stop`, `mipspmu_read`, `mipspmu_enable`, `mipspmu_disable`.
- Hardware helpers: `mipsxx_pmu_read_counter*`, `mipsxx_pmu_write_counter*`, `mipsxx_pmu_read_control`, `mipsxx_pmu_write_control`.

## Control flow
`init_hw_perf_events()` runs at `early_initcall`, detects the CPU-specific PMU shape, selects event maps, determines counter width/overflow semantics, resets counters on all CPUs, and registers the PMU as `"cpu"`. For each perf event, `__hw_perf_event_init()` translates the perf attribute into a `struct mips_perf_event`, populates `hw_perf_event`, and validates event groups. Runtime operations allocate a free counter, program control and period state, and update software counts from hardware. Overflow handling enters via `mipsxx_pmu_handle_irq()`, pauses counters, scans active slots for overflow bits, services each event through `handle_associated_event()`, resumes counters, and runs deferred irq work.

## Dependencies
The file depends on Linux perf core types from `<linux/perf_event.h>`, per-CPU and IRQ helpers, and MIPS CP0 perf counter accessors from the architecture headers. It also relies on stack trace and interrupt register helpers for sampling context. Build behavior is heavily gated by CPU and configuration macros such as `CONFIG_MIPS_MT_SMP` and `CONFIG_MIPS_PERF_SHARED_TC_COUNTERS`.

## Integration points
It integrates upward with the generic perf PMU framework through `struct pmu pmu` and `perf_pmu_register()`. It integrates downward with CP0 perf counter registers and MIPS-specific IRQ routing, including timer-shared interrupt handling when no dedicated perf IRQ exists. CPU-family selection logic ties the file to many MIPS cores, including Loongson, Octeon, BMIPS, and classic MIPSxx designs.

## Risks
Correctness depends on CPU-specific event encodings, counter bank selection, and overflow bit handling matching the actual core. Shared-thread-counter configurations add locking and swizzling complexity. Group validation and raw-event mapping are easy places for silent miscounting if event ranges or counter masks are wrong. The interrupt path also assumes pause/resume sequencing prevents races with counter reprogramming.

## Test/build signals
There are no self-tests in the file. The main signals are successful compilation under the relevant CPU configuration matrix, boot logs from `init_hw_perf_events()` announcing PMU enablement, and runtime `perf` behavior such as event creation, counting, sampling, and overflow interrupts on supported MIPS CPUs.
