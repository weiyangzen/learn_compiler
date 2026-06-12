# Research: sources/linux/arch/arm/include/asm/mpu.h

## Purpose
MPU D/I Size Register fields The D/I RSR value for an enabled region spanning the whole of memory

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `pmsav7_adjust_lowmem_bounds`, `pmsav8_adjust_lowmem_bounds`, `pmsav7_setup`, `pmsav8_setup`.
- Important data structures include structs `mpu_rgn`, `mpu_rgn_info`.
- Notable macros or constants include `__ARM_MPU_H`, `MPUIR_nU`, `MPUIR_DREGION`, `MPUIR_IREGION`, `MPUIR_DREGION_SZMASK`, `MPUIR_IREGION_SZMASK`, `MMFR0_PMSA`, `MMFR0_PMSAv7`, and 37 more.
- Extern symbols referenced or declared here include `mpu_rgn_info`, `pmsav7_adjust_lowmem_bounds`, `pmsav8_adjust_lowmem_bounds`, `pmsav7_setup`, `pmsav8_setup`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_SMP`, `CONFIG_CPU_V7M`, `CONFIG_ARM_MPU`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `pmsav7_adjust_lowmem_bounds`, `pmsav8_adjust_lowmem_bounds`, `pmsav7_setup`, `pmsav8_setup` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Struct-level dependencies visible here include `mpu_rgn`, `mpu_rgn_info`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_SMP`, `CONFIG_CPU_V7M`, `CONFIG_ARM_MPU`.

## Integration Points
- Integration happens through other ARM architecture code and any drivers or subsystems that need the declarations or constants exported here.
- Key integration hooks visible in this file are `mpu_rgn_info`, `pmsav7_adjust_lowmem_bounds`, `pmsav8_adjust_lowmem_bounds`, `pmsav7_setup`, `pmsav8_setup`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `__ARM_MPU_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 3 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
