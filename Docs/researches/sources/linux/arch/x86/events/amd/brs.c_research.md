# Research: sources/linux/arch/x86/events/amd/brs.c

## Purpose
Implements AMD Family 19h Branch Sampling (BRS) support for perf. It configures hardware branch capture, constrains eligible events, drains sampled branches into perf’s branch-stack format, and manages context-switch and low-power interactions.

## Important APIs/Data Structures
Important functions are `amd_brs_init`, `amd_brs_hw_config`, `amd_brs_enable`, `amd_brs_disable`, `amd_brs_drain`, `amd_pmu_brs_sched_task`, and `perf_amd_brs_lopwr_cb`. The core hardware view is `union amd_debug_extn_cfg`, which exposes fields like `brsmen`, `vb`, `msroff`, and `pmc`, and the file uses per-CPU `cpu_hw_events` state such as `lbr_users`, `brs_active`, `lbr_entries`, and `lbr_stack`.

## Control Flow
Initialization checks CPU family and `X86_FEATURE_BRS`, then advertises a 16-entry branch stack. `amd_brs_hw_config` rejects non-sampling, frequency-mode, or non-retired-taken-branch events and marks successful events with `PERF_X86_EVENT_AMD_BRS`. At runtime enable/disable helpers program `MSR_AMD_DBG_EXTN_CFG`; `amd_brs_drain` reads the sampled `from/to` MSRs in reverse chronological order, applies privilege-level filtering, stops at poisoned entries, and writes perf branch entries; scheduler and low-power hooks poison stale buffers or temporarily clear hardware enablement.

## Dependencies
Depends on x86 perf core structures in `../perf_event.h`, AMD branch MSR definitions, `cpu_hw_events`, and feature detection from `asm/cpufeature.h`. It also integrates with the static-call based low-power callback infrastructure.

## Integration Points
This file plugs into `amd/core.c` through static-call hooks for branch-stack configuration, reset, add, and delete operations. It also participates in perf scheduling by poisoning state on task switch and integrates with ACPI low-power entry/exit through `perf_lopwr_cb`.

## Risks
BRS has unusual semantics because it saturates a small hardware buffer and delays PMI delivery. The code compensates by forcing event constraints and period reductions, so mistakes can badly skew sampling or attribute stale branches to the wrong task. Context-switch hygiene is especially important because entries are not PID-tagged.

## Test/Build Signals
Build signals are successful compilation under `CONFIG_PERF_EVENTS_AMD_BRS` and runtime feature detection on Zen3-class CPUs. Runtime signals are visible branch-stack capability sysfs attributes, valid sampled branch stacks from perf, correct multiplexing when multiple BRS users compete, and no stale cross-task branch leakage.
