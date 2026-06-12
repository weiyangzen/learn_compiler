# Research: sources/linux/arch/arm/include/asm/mcpm.h

## Purpose
Maximum number of possible clusters / CPUs per cluster.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `mcpm_entry_point`, `mcpm_set_entry_vector`, `mcpm_set_early_poke`, `mcpm_is_available`, `mcpm_cpu_power_up`, `mcpm_cpu_power_down`, `mcpm_wait_for_cpu_powerdown`, `mcpm_cpu_suspend`, and 3 more.
- Important data structures include structs `mcpm_platform_ops`, `mcpm_sync_struct`, `sync_struct`.
- Notable macros or constants include `MCPM_H`, `MAX_CPUS_PER_CLUSTER`, `MAX_NR_CLUSTERS`, `__CACHE_WRITEBACK_GRANULE`, `CPU_DOWN`, `CPU_COMING_UP`, `CPU_UP`, `CPU_GOING_DOWN`, and 10 more.
- Extern symbols referenced or declared here include `mcpm_entry_point`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_MCPM_QUAD_CLUSTER`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `mcpm_entry_point`, `mcpm_set_entry_vector`, `mcpm_set_early_poke`, `mcpm_is_available`, and 7 more mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/types.h`, `asm/cacheflush.h`, `asm/asm-offsets.h`.
- Struct-level dependencies visible here include `mcpm_platform_ops`, `mcpm_sync_struct`, `sync_struct`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_MCPM_QUAD_CLUSTER`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `mcpm_entry_point`, `mcpm_set_entry_vector`, `mcpm_set_early_poke`, `mcpm_is_available`, `mcpm_cpu_power_up`, `mcpm_cpu_power_down`, `mcpm_wait_for_cpu_powerdown`, `mcpm_cpu_suspend`, and 3 more; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The main risk is contract drift between this header and the implementation sites that rely on it in early boot or other low-level paths.

## Test/Build Signals
- Header guard `MCPM_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
