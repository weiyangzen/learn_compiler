# Research: sources/linux/arch/x86/events/perf_event.h

## Purpose
This header is the central contract for the x86 perf PMU implementation. It defines the shared data structures, flag space, helper macros, and function prototypes that Intel, AMD, and Zhaoxin PMU backends use to register events, schedule counters, manage PEBS/LBR/BTS state, and integrate with the generic perf core.

## Important APIs/Data Structures
- `struct event_constraint` models counter placement constraints with masks, match codes, weights, overlap hints, and flag requirements.
- `struct cpu_hw_events` is the main per-CPU runtime container for active events, assignments, PEBS/LBR state, guest-switch MSRs, exclusive counter tracking, and vendor-specific state such as AMD northbridge references.
- `struct x86_pmu` is the backend vtable and capability descriptor. It carries hooks for IRQ handling, event enable/disable, scheduling, PEBS support, address mapping, and PMU capabilities.
- `struct x86_hybrid_pmu` extends the PMU contract for hybrid CPUs with per-class masks, extra-reg tables, and PEBS data-source metadata.
- Constraint and extra-register macros such as `EVENT_CONSTRAINT`, `FIXED_EVENT_CONSTRAINT`, `INTEL_*_CONSTRAINT`, and `EVENT_EXTRA_REG` let backend files declare counter topology declaratively.
- Static calls such as `DECLARE_STATIC_CALL(x86_pmu_set_period, *x86_pmu.set_period)` and related PEBS hooks allow hot backend dispatch with low call overhead.
- Branch helpers `branch_type()`, `branch_type_fused()`, and `common_branch_type()` expose branch classification services used by LBR consumers.

## Control Flow
- Backend init files populate `x86_pmu` with vendor-specific handlers and masks, then generic perf code calls through this contract during event init, scheduling, enable, read, PMI handling, and teardown.
- Event scheduling flows through `get_event_constraints()`, `perf_assign_events()`, and `x86_schedule_events()` using the constraint tables defined here.
- PMIs are handled by backend `handle_irq` callbacks, but they update generic event state through helpers declared here such as `x86_pmu_enable_event()`, `x86_pmu_stop()`, and the PEBS/LBR helpers.
- Hybrid-aware accessors (`hybrid()`, `hybrid_var()`, `hybrid_bit()`) select either the global `x86_pmu` view or the PMU-class-specific one at runtime.

## Dependencies
- Pulls in generic perf definitions from `<linux/perf_event.h>`.
- Depends on x86 architectural state headers such as `<asm/fpu/xstate.h>`, `<asm/intel_ds.h>`, `<asm/cpu.h>`, and `<asm/msr.h>`.
- Includes `perf_event_flags.h` twice: once to build the enum values and once to assert flag-space layout.

## Integration Points
- Consumed directly by backend implementations under `arch/x86/events/`, including Intel, AMD, and Zhaoxin code.
- Bridges generic perf core code to x86-specific hardware programming and to trace features such as BTS, LBR, PEBS, and AMD BRS.
- Exposes optional stubs for config-dependent features, so other code can call PMU helpers without scattering `#ifdef`s.

## Risks
- The file is heavily ABI-like inside the x86 perf subsystem; field ordering and mask semantics are easy to break across many backends.
- Constraint mis-specification can cause unschedulable groups, incorrect counter assignment, or exponential rescheduling behavior for overlap-heavy tables.
- Conditional stubs can hide missing functionality until runtime, especially across Intel/AMD feature matrices.

## Test/Build Signals
- Build-time assertions validate perf-flag encoding.
- The header contains many config-sensitive inline stubs, so successful builds across different `CONFIG_CPU_SUP_*`, PEBS, LBR, AMD BRS, and hybrid-PMU combinations are meaningful coverage.
- Runtime signals depend on backend registration succeeding and on perf event scheduling, PMI delivery, PEBS/LBR capture, and user-facing sysfs/perf behavior matching the masks and constraints declared here.
