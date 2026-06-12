# Research: sources/linux/arch/x86/events/amd/lbr.c

## Purpose
This file implements AMD Last Branch Record v2 handling for the x86 perf subsystem. It translates perf branch-sampling requests into AMD LBR hardware filter state, reads branch entries out of the MSR-backed stack, performs software post-filtering, and manages LBR lifetime across event add/remove, PMU enable/disable, and task scheduling boundaries.

## Important APIs/Data Structures
- `struct branch_entry`: local decode view of the raw `FROM` and `TO` MSR layouts, including sign-extension bits, mispredict state, speculation bits, and validity bits.
- `amd_pmu_lbr_read()`: walks the hardware LBR stack, decodes entries into `struct perf_branch_entry`, sets speculation/mispredict metadata, and updates `cpu_hw_events.lbr_stack`.
- `amd_pmu_lbr_setup_filter()` and `amd_pmu_lbr_hw_config()`: map `perf_event_attr.branch_sample_type` into both a software branch type mask (`branch_reg.reg`) and the hardware suppress-mode `MSR_AMD64_LBR_SELECT` value (`branch_reg.config`).
- `amd_pmu_lbr_add()`, `amd_pmu_lbr_del()`, `amd_pmu_lbr_enable_all()`, `amd_pmu_lbr_disable_all()`: coordinate per-CPU user counts, filter programming, and hardware enable/disable with the broader x86 PMU core.
- `cpu_hw_events` fields used here: `lbr_users`, `lbr_entries`, `lbr_stack`, `lbr_select`, `lbr_sel`, `br_sel`, `last_task_ctx`, and `last_log_id`.

## Control Flow
Initialization starts in `amd_pmu_lbr_init()`, which rejects unsupported CPUs, reads CPUID leaf `0x80000022`, and publishes the LBR stack depth into `x86_pmu.lbr_nr`.

For each eligible perf event, `amd_pmu_lbr_hw_config()` calls `amd_pmu_lbr_setup_filter()`. That routine converts generic perf branch selection bits into two parallel representations:
- an `X86_BR_*` mask used later for software type filtering;
- an AMD LBR select mask, inverted because the hardware filter suppresses selected classes rather than enabling them.

When an event is installed, `amd_pmu_lbr_add()` records branch filter state in the current CPU context, increments the scheduler callback reference, and resets hardware records if this is the first active LBR user. Removal via `amd_pmu_lbr_del()` undoes the selection bookkeeping and decrements the user count.

Sampling reads go through `amd_pmu_lbr_read()`. It iterates over the hardware stack, skips invalid or erratum-marked entries, sign-extends addresses to the current virtual-address width, derives prediction/speculation metadata, stores entries into `cpu_hw_events.lbr_entries`, and sets `hw_idx = 0` because AMD’s internal renaming guarantees stack top is exposed at slot 0. After the raw read, `amd_pmu_lbr_filter()` classifies branch types in software, adjusts fused branch source addresses, optionally saves normalized branch type metadata, invalidates non-matching entries, and compacts the array.

Runtime enablement flows through `amd_pmu_lbr_enable_all()`, which programs `MSR_AMD64_LBR_SELECT`, optionally enables freeze-on-PMI in `MSR_IA32_DEBUGCTLMSR`, and sets `DBG_EXTN_CFG_LBRV2EN`. `amd_pmu_lbr_disable_all()` delegates to the lower-level disable helper. `amd_pmu_lbr_sched_task()` resets the stack on task switch-in because AMD records are not address-space tagged.

## Dependencies
- Linux perf core types from `<linux/perf_event.h>` and x86 perf internals from `../perf_event.h`.
- MSR access helpers `rdmsrq()` and `wrmsrq()`.
- Global PMU state in `x86_pmu` and per-CPU state in `cpu_hw_events`.
- Branch classification helpers such as `branch_type_fused()`, `common_branch_type()`, `has_branch_stack()`, and scheduler callback helpers `perf_sched_cb_inc()` / `perf_sched_cb_dec()`.
- CPU feature and CPUID helpers, including `boot_cpu_has()` and `cpuid_ebx()`.

## Integration Points
- Hooks into the generic x86 PMU flow by exposing `amd_pmu_lbr_hw_config()`, `amd_pmu_lbr_add()`, `amd_pmu_lbr_del()`, `amd_pmu_lbr_enable_all()`, `amd_pmu_lbr_disable_all()`, and `amd_pmu_lbr_sched_task()`.
- Consumes perf branch sampling attributes and produces `perf_branch_entry` arrays for sample delivery.
- Shares `cpu_hw_events` state with the larger x86 PMU core, so correctness depends on the core calling these hooks in the expected event lifecycle.

## Risks
- Filter semantics are easy to misread because hardware selection is inverted into suppress bits; regressions here would silently over- or under-capture branches.
- The software compaction path mutates `lbr_entries` in place; off-by-one mistakes would corrupt branch stacks rather than fail loudly.
- The code assumes fused-branch classification and AMD stack-top semantics stay aligned with hardware behavior.
- Task-switch resets are correctness-critical because stale records from another address space could otherwise be misattributed.
- Unsupported branch-sampling modes return `-EOPNOTSUPP`; any mismatch with perf userspace expectations can surface as feature gaps rather than explicit runtime faults.

## Test/Build Signals
- The file is plain C in the AMD x86 perf area and relies on kernel perf/MSR infrastructure; build success mainly signals interface compatibility with x86 perf headers and helper APIs.
- Useful runtime signals would be successful LBR PMU initialization on AMD CPUs with `X86_FEATURE_AMD_LBR_V2`, correct branch stack population, and proper rejection of unsupported branch sample modes.
- Feature gating is explicit: CPUs lacking PMU version 2 support or AMD LBR v2 support return `-EOPNOTSUPP` during init.
