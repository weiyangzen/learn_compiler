# Research: sources/linux/arch/arm/mm/cache-tauros2.c
## Purpose
This file implements Tauros2 L2 cache support for Marvell PJ1/PJ4-class CPUs, handling both ARMv5 systems that need explicit outer-cache callbacks and ARMv7 systems where only enable/configuration logic is needed.

## Important APIs/Data Structures
- ARMv5 outer-cache callbacks: `tauros2_inv_range`, `tauros2_clean_range`, `tauros2_flush_range`, `tauros2_disable`, `tauros2_resume`.
- Feature/config helpers: `read_extra_features`, `write_extra_features`, `read_mmfr3`, `read_actlr`, `enable_extra_feature`.
- Init entry points: `tauros2_internal_init`, `tauros2_init`.

## Control Flow
Initialization optionally reads `marvell,tauros2-cache-features` from DT, then `tauros2_internal_init()` programs prefetch and burst8 feature bits. For ARMv5 Tauros2 systems it enables L2 through the CPU extra-features register and installs explicit outer-cache maintenance callbacks plus disable/resume hooks. For ARMv7/PJ4 systems it detects hierarchical cache-op support through MMFR3 and enables L2 by setting the ACTLR bit, but does not register outer-cache callbacks because the v7 cache code already covers maintenance.

## Dependencies
It depends on CP15, CPU ID helpers, DT helpers, and the global `outer_cache` interface. Hardware definitions come from `<asm/hardware/cache-tauros2.h>`.

## Integration Points
`Makefile` builds it for `CONFIG_CACHE_TAUROS2`. It integrates with DT through the optional features property and with the outer-cache API only on pre-v7 CPUs, reflecting the comment that ARMv7 hierarchical ops subsume explicit outer-cache handling.

## Risks
Correct mode detection is critical: if an ARMv7-capable Tauros2 system were treated as ARMv5 or vice versa, maintenance ownership would be wrong. The file also mutates CPU feature registers directly, so an incorrect feature mask or firmware setup can alter cache behavior globally.

## Test/Build Signals
Build signal is `CONFIG_CACHE_TAUROS2`. Runtime signals are init log messages showing feature enable/disable choices and whether the driver initialized in `ARMv5` or `ARMv7` mode. Coherency and suspend/resume behavior on Tauros2 systems are the main validation points.
