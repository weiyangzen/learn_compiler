# Research: sources/linux/arch/x86/kernel/apic/hw_nmi.c

## Purpose
`hw_nmi.c` contains APIC-related architecture glue for the hardware NMI watchdog and NMI-based CPU backtraces on x86.

## Important APIs/data structures
- `hw_nmi_get_sample_period()`: computes perf-based hardlockup sample period from `cpu_khz`.
- `arch_trigger_cpumask_backtrace()`: public architecture hook to trigger NMI backtraces.
- `nmi_raise_cpu_backtrace()`: uses `__apic_send_IPI_mask(..., NMI_VECTOR)`.
- `nmi_cpu_backtrace_handler()`: registered local-NMI handler that calls `nmi_cpu_backtrace(regs)`.

## Control flow
- If `CONFIG_HARDLOCKUP_DETECTOR_PERF` is enabled, sample periods are derived directly from CPU frequency and watchdog threshold.
- If the architecture supports `arch_trigger_cpumask_backtrace`, the code wraps generic backtrace orchestration with APIC NMI delivery.
- An `early_initcall` registers the NMI handler for `NMI_LOCAL`.

## Dependencies
- Depends on generic NMI, notifier, kdebug, kprobe, and APIC interfaces.
- Uses APIC IPI wrappers defined through the APIC static-call machinery.

## Integration points
- Feeds hardlockup detection configuration.
- Supplies the architecture implementation used by panic/debug backtrace infrastructure for cross-CPU stack capture.

## Risks
- NMI backtrace delivery assumes APIC NMI routing is functional; failures here would degrade crash diagnostics rather than regular interrupt delivery.
- Because this runs in NMI context, callbacks must remain minimal and reentrancy-safe.

## Test/build signals
- Controlled by config gates around hardlockup detection and architecture backtrace support.
- `NOKPROBE_SYMBOL` on the handler is a strong signal that probing/debug instrumentation must not wrap this path.
