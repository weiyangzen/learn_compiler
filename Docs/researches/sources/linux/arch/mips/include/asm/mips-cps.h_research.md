# Research: sources/linux/arch/mips/include/asm/mips-cps.h

## Purpose
This header is the umbrella interface for CPS-class MIPS systems. It provides generic accessor-generation macros for CM/CPC/GIC register blocks and higher-level helpers that derive cluster/core/VP topology from CM/CPC state.

## Important APIs/data structures
- Accessor generators `CPS_ACCESSOR_A/R/W/M`, `CPS_ACCESSOR_RO/WO/RW`.
- `__cps_access_bad_size()`: compile-time error hook for invalid accessor widths.
- Topology helpers: `mips_cps_numclusters()`, `mips_cps_cluster_config()`, `mips_cps_numcores()`, `mips_cps_numiocu()`, `mips_cps_numvps()`, `mips_cps_multicluster_cpus()`, `mips_cps_first_online_in_cluster()`.
- Includes and composes `mips-cm.h`, `mips-cpc.h`, and `mips-gic.h`.

## Control flow
1. Accessor macros produce per-register address, read, write, and bit-change helpers.
2. For 64-bit registers, read/write helpers branch on `mips_cm_is64` to choose native 64-bit MMIO or paired 32-bit accesses.
3. Topology helpers first test CM presence or revision.
4. Cluster/core queries may lock redirect regions via `mips_cm_lock_other()` to read remote cluster/core state safely.
5. `mips_cps_multicluster_cpus()` infers cluster spread from CPU numbering conventions.

## Dependencies
- Includes `bitfield.h`, `cpumask.h`, `io.h`, and `types.h`.
- Depends on globals and helpers defined in the included CM/CPC/GIC headers.
- Uses CPU topology helpers like `cpu_cluster()` and `cpu_data`.

## Integration points
- Foundation for all CPS-aware MIPS code touching coherence, power, interrupt, or topology state.
- Topology results feed SMP bring-up, interrupt routing, and scheduler/cluster decisions.

## Risks
- Accessor macros are powerful but easy to misuse; an incorrect width or offset creates silent MMIO corruption.
- The remote-cluster logic relies on revision-specific behavior and correct lock discipline.
- `mips_cps_numvps()` blends MT and r6 VP feature checks, so wrong capability macros would skew topology.

## Test/build signals
- Build signal is successful generation of the CM/CPC/GIC helper families and correct compile-time rejection of bad widths.
- Runtime signals include accurate cluster/core counts and correct remote-register access on CPS hardware.
