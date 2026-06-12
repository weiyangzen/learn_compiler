# Research: sources/linux/arch/arm/mm/Kconfig

## Purpose
This Kconfig file defines the ARM memory-management capability matrix for this directory: CPU families, abort models, cache models, TLB/copy helpers, outer-cache controllers, and related processor features such as LPAE, Thumb, endianness, and DMA memory policy.

## Important APIs/Data Structures
The main interface is the set of `config` symbols, especially `CPU_*`, `CPU_ABRT_*`, `CPU_CACHE_*`, `CPU_TLB_*`, `OUTER_CACHE`, `CACHE_L2X0`, `CACHE_B15_RAC`, `CACHE_FEROCEON_L2`, `CACHE_TAUROS2`, `CACHE_UNIPHIER`, and `CACHE_XSC3L2`. Hidden selectors such as `CPU_32v4T`, `CPU_CACHE_VIVT`, and `OUTER_CACHE_SYNC` encode implementation traits that the Makefile later consumes.

## Control Flow
Selection starts from a concrete CPU choice, which `select`s an abort model, cache model, TLB model, and architectural traits. Feature sections then gate optional subsystems such as `ARM_LPAE` or `CACHE_L2X0_PMU`. Errata options under `if CACHE_L2X0` refine runtime behavior in `cache-l2x0.c` without changing the high-level object choice.

## Dependencies
The file depends on Kconfig semantics plus architecture-wide symbols such as `MMU`, `PERF_EVENTS`, `ARCH_BRCMSTB`, `ARCH_MVEBU`, `ARCH_UNIPHIER`, `CPU_V7`, and `STRICT_KERNEL_RWX`. It does not implement behavior itself; it supplies compile-time contracts to the assembly and C backends in this directory.

## Integration Points
The direct consumer is `sources/linux/arch/arm/mm/Makefile`, which maps these symbols to object files like `abort-ev6.o`, `cache-v7.o`, or `cache-uniphier.o`. The reports for the cache and abort sources line up with the symbol families defined here.

## Risks
Mis-specified `select` chains can produce kernels that compile the wrong abort or cache backend for a CPU. Several options are intentionally hidden or indirectly selected, so board code can accidentally expose broken combinations if it selects capability flags inconsistently. The L2X0 errata options are especially high impact because they alter correctness rather than only performance.

## Test/Build Signals
Useful build signals are whether the final configuration selects the expected `CPU_ABRT_*`, `CPU_CACHE_*`, and `CACHE_*` symbols for a target CPU. Successful integration is visible when the Makefile pulls in the matching objects and the kernel links without missing symbol errors across the chosen cache/abort families.
