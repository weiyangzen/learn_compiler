# Research: sources/linux/arch/mips/include/asm/mips-cpc.h

## Purpose
This header defines the Cluster Power Controller (CPC) interface for CPS MIPS systems. It provides probe/presence helpers, register accessors for global and core-local CPC blocks, and the bitfield map for core power sequencing and cluster endianness control.

## Important APIs/data structures
- External state/APIs: `mips_cpc_base`, `mips_cpc_default_phys_base()`, `mips_cpc_probe()`, `mips_cpc_present()`, `mips_cpc_lock_other()`, `mips_cpc_unlock_other()`.
- Accessor generators `CPC_ACCESSOR_RO/RW`, `CPC_CX_ACCESSOR_RO/RW`.
- Registers including `access`, `seqdel`, `rail`, `resetlen`, `revision`, `pwrup_ctl`, `config`, `sys_config`, and per-core `cmd`, `stat_conf`, `other`, `vp_stop`, `vp_run`, `vp_running`, `config`.
- Command/field bits like `CPC_PWRUP_CTL_CM_PWRUP`, `CPC_Cx_CMD_PWRDOWN`, `CPC_Cx_STAT_CONF_SEQSTATE_*`.

## Control flow
1. Early boot probes CPC presence and maps `mips_cpc_base`.
2. Callers guard use with `mips_cpc_present()`.
3. Generated accessors read/write CPC global registers or per-core local/redirect blocks.
4. Cross-core operations take the lock pair `mips_cpc_lock_other()` / `mips_cpc_unlock_other()` around redirect-region access.
5. Power-management code issues core commands and polls status/config bits.

## Dependencies
- Must be included through `asm/mips-cps.h`.
- Depends on `CPS_ACCESSOR_*` macros and CM coordination for redirect-region stability.

## Integration points
- Used by SMP bring-up/teardown, cluster power management, and CM/CPC coordinated access on CPS systems.
- `mips_cps.h` uses CPC mirrors to inspect powered-down clusters on CM 3.5+ systems.

## Risks
- Cross-core redirect access is concurrency-sensitive; failing to hold the "other" lock pair can redirect accesses to the wrong core.
- Power commands are low-level and can affect core liveness immediately.
- Conditional stubs when `CONFIG_MIPS_CPC` is disabled mean call sites must tolerate the feature being absent.

## Test/build signals
- Build signal is successful inclusion through `mips-cps.h` and correct stubbing under disabled configs.
- Runtime signals are successful CPC probe, correct cluster power transitions, and stable cross-core status inspection.
