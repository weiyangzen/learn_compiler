# Research: sources/linux/arch/mips/kernel/pm-cps.c

## Purpose
This file implements power-management support for MIPS Coherent Processing System (CPS) CPUs, especially entry into non-coherent idle or power-gated states. It generates low-level state-entry code at runtime and coordinates coupled VPEs/cores during deep idle transitions.

## Important APIs/data structures
- `cps_pm_support_state()` and `cps_pm_enter_state()`: public state-query and entry APIs.
- Per-CPU state: `nc_asm_enter`, `ready_count`, `online_coupled`, `pm_barrier`, and `cps_cpu_state`.
- Runtime codegen helpers: `cps_gen_cache_routine`, `cps_gen_flush_fsb`, `cps_gen_set_top_bit`, `cps_gen_entry_code`.
- Init/hotplug hooks: `cps_pm_online_cpu`, `cps_pm_power_notifier`, `cps_pm_init`.
- `cps_nc_entry_fn`: generated function type used to enter/exit non-coherent states.

## Control flow
At init, `cps_pm_init()` determines supported CPS power states, allocates per-core resources, generates entry code for each supported state, registers CPU hotplug handling, and installs power-management notification. When a CPU enters a state through `cps_pm_enter_state()`, it computes the coupled online set, optionally prepares restart state for power gating, temporarily removes itself from the coherent mask, creates a non-coherent mapping for the shared ready counter, synchronizes with siblings through `coupled_barrier()`, and jumps into generated assembly. On return it restores coherence state and may send IPIs to wake coupled wait-state siblings.

## Dependencies
This file depends on CPS-specific boot configuration, SMP sibling maps, CPU PM support, cache descriptors, and the MIPS `uasm` runtime assembler. It also uses non-coherent mappings, per-CPU storage, and suspend/cpuhotplug infrastructure from generic kernel code.

## Integration points
It sits between higher-level idle/suspend management and hardware-specific CPS state transitions. It also integrates with CPS SMP boot restoration by writing restart PCs/GPs into `mips_cps_cluster_bootcfg` structures before power gating.

## Risks
The file is synchronization-heavy and architecture-specific. Errors in generated cache-flush code, barrier sequencing, or coherent-mask updates can deadlock siblings or resume with stale cache state. Power-gated restore depends on CPS SMP being active; unsupported topologies correctly return `-EINVAL`, but mismatched platform setup would still be high-risk.

## Test/build signals
Relevant build signals are successful compilation with CPS and optional CPU PM configurations enabled. Runtime signals include successful deep-idle entry/exit, correct coupled-core wakeups, and absence of hangs during CPU hotplug, suspend, or power-gated idle on CPS hardware.
