# Research: sources/linux/arch/s390/include/asm/perf_event.h

## Purpose
Defines s390-specific perf event metadata, PMU state bits, sysfs attribute helpers, and register-sampling conventions.

## Important APIs/data structures
Important content includes PMU state flags such as `PMU_F_RESERVED` and `PMU_F_ERR_MASK`, sysfs helper declarations `cpumf_cf_event_group()` and `cpumf_events_sysfs_show()`, macros `CPUMF_EVENT_ATTR`/`CPUMF_EVENT_PTR`, and sampling helpers `perf_arch_instruction_pointer()`, `perf_arch_misc_flags()`, `perf_arch_bpf_user_pt_regs()`, and `perf_arch_fetch_caller_regs()`. `struct perf_sf_sde_regs` carries sample-entry metadata.

## Control flow
The header mainly standardizes how perf constructs event attributes and synthetic register samples. `perf_arch_fetch_caller_regs()` fills a minimal `pt_regs` snapshot from the current call context for profiling/reporting.

## Dependencies
Depends on generic perf event infrastructure, device sysfs helpers, and stack-trace/register layout types.

## Integration points
Used by s390 PMU implementations, cpumf sysfs exposure, perf sampling, and BPF consumers that access user pt_regs through perf.

## Risks
Register-sample conventions must match what perf tooling expects. Any mismatch in instruction-pointer or frame-pointer capture can degrade callchain/report accuracy without causing obvious kernel failures.

## Test/build signals
Signals come from perf event enumeration in sysfs, successful sampling, and accurate callchain/IP reporting on s390 workloads.
