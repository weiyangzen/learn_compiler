# Research: sources/linux/arch/arm/common/mcpm_entry.c

## Purpose
Implements the runtime half of ARM MCPM multi-cluster power management. It tracks per-cluster and per-CPU up/down state, coordinates race-free cluster teardown/setup, exposes entry-vector programming for powered-up CPUs, and bridges generic callers to platform-provided `mcpm_platform_ops`.

## Important APIs/data structures
- `struct sync_struct mcpm_sync`: shared state backing CPU/cluster state transitions.
- `mcpm_set_entry_vector()` and `mcpm_set_early_poke()`: publish resume targets and optional early MMIO writes consumed by `mcpm_head.S`.
- `mcpm_platform_register()`, `mcpm_is_available()`: install and query platform hooks.
- `mcpm_cpu_power_up()`, `mcpm_cpu_power_down()`, `mcpm_cpu_suspend()`, `mcpm_cpu_powered_up()`, `mcpm_wait_for_cpu_powerdown()`: main exported lifecycle entry points.
- `mcpm_cpu_use_count[][]` plus `mcpm_lock`: logical reference counts and serialization for power state changes.
- Internal helpers `__mcpm_cpu_going_down()`, `__mcpm_cpu_down()`, `__mcpm_outbound_enter_critical()`, `__mcpm_outbound_leave_critical()`: enforce ordering and critical-section rules.

## Control flow
`mcpm_cpu_power_up()` disables local IRQs, locks `mcpm_lock`, increments use counts, decides whether the target CPU and cluster are currently down, and calls `platform_ops->cluster_powerup()` before `cpu_powerup()` when needed. `mcpm_cpu_power_down()` reads MPIDR, marks the current CPU going down, decrements use counts, and if it is the last man and wins the outbound critical section, performs platform cluster teardown preparation, disables cluster cache coherency, marks the cluster down, then executes `wfi()` and re-enters through `cpu_reset()`/`mcpm_entry_point`. If another power-up raced in, it still follows the resume-style re-entry path after local cache disable. `mcpm_cpu_powered_up()` is the inbound acknowledgement path after low-level bring-up: it restores use counts and invokes optional `cluster_is_up()` / `cpu_is_up()` hooks. `mcpm_sync_init()` seeds all sync state, marks the boot cluster online, and publishes the optional physical `power_up_setup` hook for assembly code.

## Dependencies
Depends on `asm/mcpm.h` state layouts and platform op contracts, cache synchronization helpers from `asm/cacheflush.h`, physical-symbol translation via `asm/idmap.h`, MPIDR helpers from `asm/cputype.h`, and suspend/reset helpers from `asm/suspend.h`. It also relies on barrier/idle instructions (`dmb`, `sev`, `wfi`) and on assembly symbols defined in `mcpm_head.S`.

## Integration points
Integrates upward with ARM SMP/hotplug code through callers such as `mcpm_platsmp.c`, and downward with SoC-specific MCPM implementations via `mcpm_platform_ops`. Shared variables `mcpm_entry_vectors`, `mcpm_entry_early_pokes`, and `mcpm_power_up_setup_phys` are consumed by `mcpm_head.S`. `mcpm_loopback()` uses the generic CPU suspend framework to soft-restart through the MCPM path.

## Risks
Correctness depends on exact cache-maintenance and barrier placement; stale state visibility would break the race-avoidance protocol. Misreported `mcpm_cpu_use_count` values trigger `BUG_ON()`, so any platform misuse is fatal. The code assumes physical/logical CPU mapping constraints and a functioning reset path back into `mcpm_entry_point`. Non-secure or partially coherent platforms are explicitly delicate during cache-disable transitions.

## Test/build signals
Build is gated by ARM MCPM support and references `CONFIG_ARM_CPU_SUSPEND` for loopback code. Runtime signals are mostly `pr_debug`, `pr_warn`, and hard `BUG/WARN` assertions. Successful integration requires the companion assembly entry code and a platform implementation supplying `mcpm_platform_ops`.
