# Research: sources/linux/arch/arm/mach-omap2/wd_timer.c

## Purpose
OMAP watchdog-management helper focused on SoC reset behavior. It provides the post-softreset watchdog-disable sequence and a combined reset routine that waits for the hwmod reset-done bit before disarming the watchdog.

## Important APIs/Data Structures
Notable callable symbols: `omap2_wd_timer_disable`, `pr_err`, `omap_hwmod_get_mpu_rt_va`, `writel_relaxed`, `cpu_relax`, `omap2_wd_timer_reset`, `omap_hwmod_softreset`, `udelay`.
Notable structs/types: `omap_hwmod`.
Notable constants/macros: `OMAP_WDT_WPS`, `OMAP_WDT_SPR`.

## Control Flow
`omap2_wd_timer_reset()` performs an OCP soft reset through hwmod, polls for `RESETDONE`, optionally waits the class-specific delay, and then calls `omap2_wd_timer_disable()` because OMAP2/3 hardware rearms the watchdog after reset. `omap2_wd_timer_disable()` issues the mandatory `0xAAAA`/`0x5555` sequence while polling the write-posted status bit.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/io.h`, `linux/err.h`, `linux/platform_data/omap-wd-timer.h`, `omap_hwmod.h`, `omap_device.h`, `wd_timer.h`, `common.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports.

## Risks
Uses polling and timing-sensitive waits, which are fragile across silicon revisions and difficult to exercise automatically; touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
no dedicated self-test hooks are present; validation is mostly build coverage plus boot-time exercise on matching hardware.
