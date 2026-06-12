# Research: sources/linux/arch/x86/include/asm/tsc.h

## Purpose
Defines the x86 timestamp-counter access API, TSC initialization hooks, and stability/synchronization interfaces used by sched-clock, clocksource, and tracing code.

## Important APIs/Data Structures
Core inline readers are `rdtsc()`, `rdtsc_ordered()`, and `get_cycles()`, with `cycles_t` as the standard cycle counter type. The header also exports state and hooks such as `cpu_khz`, `tsc_khz`, `disable_TSC()`, `tsc_early_init()`, `tsc_init()`, `mark_tsc_unstable()`, `unsynchronized_tsc()`, `check_tsc_unstable()`, `mark_tsc_async_resets()`, `native_calibrate_*()`, `native_sched_clock_from_tsc()`, `tsc_store_and_check_tsc_adjust()`, `tsc_verify_tsc_adjust()`, and `check_tsc_sync_target()`.

## Control Flow
Early boot calibrates and initializes the TSC via `tsc_early_init()` and `tsc_init()`, later users read it through `rdtsc()` or the more ordered `rdtsc_ordered()`, and clock/timing code consults the reliability and synchronization helpers when deciding whether the TSC is trustworthy. `rdtsc_ordered()` dynamically selects `rdtsc`, `lfence; rdtsc`, or `rdtscp` through the alternative patching mechanism based on CPU features.

## Dependencies
The file depends on x86 assembly helper macros, CPUID feature detection, processor definitions, and MSR helpers. `CONFIG_X86_TSC` controls whether synchronization helpers and `tsc_async_resets` are real symbols or stubbed out.

## Integration Points
This header is central to x86 timing: sched-clock, tracing, perf, delay loops, and other cycle consumers all use these accessors or declarations. Reliability state feeds clocksource selection and cross-CPU monotonicity expectations.

## Risks
The comments call out the core risk directly: unordered `RDTSC` can execute speculatively and appear non-monotonic across CPUs, while even ordered reads depend on synchronized hardware. Misusing `get_cycles()` on platforms without TSC support or ignoring instability signals can corrupt timekeeping and profiling.

## Test/Build Signals
`CONFIG_X86_TSC` and CPU feature alternatives are strong build/runtime signals. Runtime validation comes from TSC calibration, synchronization checks, clocksource reliability decisions, and observing monotonic behavior under cross-CPU workloads and suspend/resume transitions.
