# Research: sources/linux/arch/arm/include/asm/hardware/cache-l2x0.h

## Purpose
The lockdown registers repeat 8 times for L310, the L210 has only one D and one I lockdown register at 0x0900 and 0x0904.

## Important APIs/Data Structures
- Functions and inline entry points exposed here include `l2x0_init`, `l2x0_of_init`, `l2x0_pmu_suspend`, `l2x0_pmu_resume`.
- Important data structures include structs `l2x0_regs`.
- Notable macros or constants include `__ASM_ARM_HARDWARE_L2X0_H`, `L2X0_CACHE_ID`, `L2X0_CACHE_TYPE`, `L2X0_CTRL`, `L2X0_AUX_CTRL`, `L310_TAG_LATENCY_CTRL`, `L310_DATA_LATENCY_CTRL`, `L2X0_EVENT_CNT_CTRL`, and 108 more.
- Extern symbols referenced or declared here include `l2x0_saved_regs`, `l2x0_init`, `l2x0_of_init`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_CACHE_L2X0`, `CONFIG_OF`, `CONFIG_CACHE_L2X0_PMU`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- Runtime behavior is thin in the header itself: helpers such as `l2x0_init`, `l2x0_of_init`, `l2x0_pmu_suspend`, `l2x0_pmu_resume` mostly compute simple values inline or forward work to out-of-line implementations.

## Dependencies
- Direct includes are `linux/errno.h`, `linux/init.h`, `linux/types.h`.
- Struct-level dependencies visible here include `l2x0_regs`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_CACHE_L2X0`, `CONFIG_OF`, `CONFIG_CACHE_L2X0_PMU`.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.
- Key integration hooks visible in this file are `l2x0_saved_regs`, `l2x0_init`, `l2x0_of_init`, `l2x0_pmu_suspend`, `l2x0_pmu_resume`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.
- Multiple `CONFIG_*` forks increase the chance of stale stubs, untested branches, or architecture-specific build regressions.

## Test/Build Signals
- Header guard `__ASM_ARM_HARDWARE_L2X0_H` is the first inclusion-sanity signal for the file.
- Compile-time or debug-oriented safety markers present here include `BUG`.
- There are 3 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
