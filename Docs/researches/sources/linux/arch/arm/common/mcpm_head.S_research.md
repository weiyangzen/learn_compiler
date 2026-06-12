# Research: sources/linux/arch/arm/common/mcpm_head.S

## Purpose
Provides the low-level assembly entry path used when a CPU is powered up through MCPM. It runs with MMU off, reconstructs shared-state addresses position-independently, coordinates first-man cluster setup using voting locks, and jumps to the programmed CPU entry vector.

## Important APIs/data structures
- `ENTRY(mcpm_entry_point)`: main low-level entry routine.
- Exported data symbols `mcpm_entry_vectors`, `mcpm_entry_early_pokes`, `mcpm_power_up_setup_phys`: shared with `mcpm_entry.c`.
- `first_man_locks`: per-cluster `vlock` storage used to elect a setup leader.
- Uses MCPM sync layout constants from `asm/mcpm.h` and lock layout from `vlock.h`.

## Control flow
On entry it normalizes execution mode/endian state, reads MPIDR to compute CPU and cluster indices, and parks unexpected CPUs in a `wfi/wfe` loop. It resolves the physical/relative addresses of its shared data, performs an optional early poke, marks the CPU `CPU_COMING_UP`, and tries to acquire the per-cluster voting lock. The winner checks cluster state: if the cluster is down, it marks `INBOUND_COMING_UP`, waits for any outbound teardown to finish or abort, optionally calls `mcpm_power_up_setup_phys` for cluster setup, marks the cluster `CLUSTER_UP`, clears the inbound state, and unlocks. Losers wait until the cluster state becomes `CLUSTER_UP`. All CPUs then optionally call the same setup hook for CPU-level work, mark themselves `CPU_UP`, wait for a nonzero entry vector in `mcpm_entry_vectors`, and branch to it.

## Dependencies
Depends on `asm/assembler.h` macros, MCPM structure offsets/constants from `asm/mcpm.h`, and the `vlock_trylock` / `vlock_unlock` routines in `vlock.S`. It assumes cache line alignment and state layout compatibility checked via the `MCPM_SYNC_CLUSTER_CPUS` assertion.

## Integration points
This file is the assembly consumer of the shared state initialized by `mcpm_entry.c`. It is reached via reset paths in `mcpm_cpu_power_down()` and platform power-up logic. The programmed entry vectors are typically `secondary_startup` or resume code. Platform setup code may be injected via `mcpm_power_up_setup_phys`.

## Risks
The code operates with MMU off and depends on physical-address correctness; a bad symbol or stale cacheline causes unrecoverable boot failures. Synchronization relies on exact barrier semantics and on `vlock` memory residing in strongly ordered/device memory. Unexpected CPU topology falls into an infinite quiet loop instead of recovery.

## Test/build signals
Build requires ARM assembly support and MCPM constants. Debug output exists only when `CONFIG_DEBUG_LL` and `DEBUG` are enabled. Link-time integration is visible through the exported symbols consumed by `mcpm_entry.c`.
