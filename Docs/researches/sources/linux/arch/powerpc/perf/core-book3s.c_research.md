# Research: sources/linux/arch/powerpc/perf/core-book3s.c

## Purpose
Implements the main perf PMU runtime for Book3S PowerPC processors. It manages event initialization, counter allocation, MMCR programming, sampling interrupts, branch-history collection, EBB support, privilege filtering, CPU hotplug preparation, and PMU registration for model-specific Book3S PMUs.

## Important APIs/data structures
- `struct cpu_hw_events`: per-CPU event state, MMCR programming, alternative-event constraint data, BHRB state, transaction state, and cached PMC values.
- PMU control path: `power_pmu_disable()`, `power_pmu_enable()`, `power_pmu_add()`, `power_pmu_del()`, `power_pmu_start()`, `power_pmu_stop()`, `power_pmu_read()`.
- Event validation and allocation: `power_pmu_event_init()`, `power_check_constraints()`, `check_excludes()`, `hw_perf_cache_event()`, `normal_pmc_alternative()`.
- Sampling/interrupt path: `record_and_restart()`, `__perf_event_interrupt()`, `perf_event_interrupt()`, `perf_arch_instruction_pointer()`, `perf_arch_misc_flags()`.
- BHRB/EBB support: `power_pmu_bhrb_*()`, `is_ebb_event()`, `ebb_event_check()`, `ebb_switch_out()`, `ebb_switch_in()`.
- Registration path: `register_power_pmu()` and boot-time selector `init_ppc64_pmu()`.

## Control flow
- Model-specific PMU drivers call `register_power_pmu()` with a populated `struct power_pmu` descriptor.
- Event initialization translates generic/cache/raw requests into PMU-specific encodings, checks blacklist and config validity, applies limited-PMC and EBB rules, validates group constraints, and reserves PMC hardware on first use.
- Add/start paths install events into per-CPU state, compute MMCR settings, preload counters for sampling periods, and unfreeze counting.
- Reads update `event->count` and `period_left`, with special handling for EBB events and POWER7 rollback behavior.
- Interrupt handling snapshots PMU state, finds overflowed counters, records samples via `record_and_restart()`, optionally captures branch stacks and data source/weight metadata, and restores MMCR state.
- CPU prep initializes per-CPU PMU state, while boot-time init chooses the first matching Book3S PMU implementation and falls back to the generic compatibility PMU.

## Dependencies
- Depends on a model-specific `struct power_pmu` descriptor supplying counter count, constraint logic, MMCR encoding, event alternatives, optional BHRB/data-source hooks, and capability flags.
- Uses PowerPC SPRs (`PMC*`, `MMCR*`, `SIAR`, `SDAR`, `SIER*`) and arch helpers for interrupt state, text address checks, and hardware feature detection.
- Integrates with perf core transaction APIs, counter reservation helpers, and per-CPU hotplug setup.
- Uses `read_bhrb()` from `bhrb.S` and interacts with callchain/IP helpers consumed by perf sampling.

## Integration points
- Serves as the central runtime for Book3S PMU model files such as power5/power8/power10 and `generic-compat-pmu.c`.
- Exposes `perf_arch_instruction_pointer()` and `perf_arch_misc_flags()` used by callchain and generic perf sampling code.
- Connects branch sampling to perf’s `PERF_SAMPLE_BRANCH_STACK` data path and EBB to userspace-managed PMU execution.
- Registers the `"cpu"` PMU for Book3S hardware and provides sysfs capability exposure including PMU name.

## Risks
- Constraint solving and alternative selection are complex; mistakes can surface as impossible group scheduling, wrong PMC assignments, or silent event miscounting.
- Interrupt/sample logic is architecture-specific and contains multiple hardware workarounds, including POWER7 rollback handling and POWER8E PMAO recovery.
- BHRB and EBB add security and context-switch sensitivity; stale branch buffers or incorrect MMCR restoration could leak data or break userspace event handling.
- The file overloads `pt_regs` fields during PMI handling, so consumers must honor those conventions exactly.

## Test/build signals
- This is the core Book3S PMU implementation selected by `CONFIG_PPC_PERF_CTRS`.
- It registers via `perf_pmu_register()` and `cpuhp_setup_state()`, showing it is production runtime code rather than a helper library.
- Numerous hardware workarounds and feature-flag branches indicate broad model coverage and high reliance on architecture-specific integration testing.
