# Research: sources/linux/arch/arm/mach-omap2/sram.c

## Purpose
Owns OMAP internal SRAM discovery, mapping, executable-copy allocation, and SoC-specific SRAM routine installation. It is the bridge between normal kernel C code and tiny routines that must execute while SDRAM or clocks are unstable.

## Important APIs/Data Structures
Notable callable symbols: `omap_sram_push_address`, `pr_err`, `ROUND_DOWN`, `IOMEM`, `omap_sram_push`, `set_memory_rw`, `fncpy`, `set_memory_rox`.
Notable constants/macros: `OMAP2_SRAM_PUB_PA`, `OMAP3_SRAM_PUB_PA`, `SRAM_BOOTLOADER_SZ`, `OMAP24XX_VA_REQINFOPERM0`, `OMAP24XX_VA_READPERM0`, `OMAP24XX_VA_WRITEPERM0`, `OMAP34XX_VA_REQINFOPERM0`, `OMAP34XX_VA_READPERM0`.

## Control Flow
`omap_sram_init()` detects accessible SRAM, maps it executable, clears the usable region, and then installs SoC-specific helpers by copying assembly entry points with `omap_sram_push()`. Runtime callers later invoke wrappers such as `omap2_sram_ddr_init()`, `omap2_sram_reprogram_sdrc()`, and `omap2_set_prcm()`, which jump into SRAM-resident routines.

## Dependencies
Direct include dependencies: `linux/module.h`, `linux/kernel.h`, `linux/init.h`, `linux/io.h`, `linux/set_memory.h`, `asm/fncpy.h`, `asm/tlb.h`, `asm/cacheflush.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports.

## Risks
Touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); contains explicit compile-time feature guards.
