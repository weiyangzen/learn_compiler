# Research: sources/linux/arch/arm/mach-omap2/control.c

## Purpose
This file implements OMAP control-module access and low-power context handling. It maps control-module MMIO from device tree, exposes read or write helpers, saves and restores OMAP3 and AM43xx control context around low-power transitions, and initializes control-related clock providers.

## Important APIs/Data Structures
Exported APIs include `omap_ctrl_readl()`, `omap_ctrl_writeb()`, `omap_ctrl_writew()`, `omap_ctrl_writel()`, `omap3_ctrl_write_boot_mode()`, `omap3_save_scratchpad_contents()`, `omap3_control_save_context()`, `omap3_control_restore_context()`, `omap3630_ctrl_disable_rta()`, `omap3_ctrl_save_padconf()`, `omap3_ctrl_init()`, `omap2_control_base_init()`, and `omap_control_init()`. Important data includes `omap3_arm_context[128]`, `omap3_secure_ram_storage`, `am43xx_control_reg_offsets[]`, and the saved-value array `am33xx_control_vals[]`. `omap_scrm_dt_match_table[]` maps DT compatibles to control-module init metadata.

## Control Flow
The file first provides control-module MMIO accessors over a mapped base and offset. OMAP3-specific helpers then program IVA boot mode, copy scratchpad contents used by resume paths, save or restore a curated set of control-module registers, optionally disable 3630 retention-till-access, and set D2D padconf pull-ups. AM43xx-specific logic saves and restores a list of wakeup-domain control registers on `CPU_CLUSTER_PM_ENTER` and `CPU_CLUSTER_PM_EXIT` when off mode is enabled. `omap2_control_base_init()` scans DT nodes and ioremaps control blocks. `omap_control_init()` then initializes clock providers either through a `scm_conf` syscon child or direct MMIO and registers the AM43xx CPU PM notifier when applicable.

## Dependencies
It depends on device-tree and syscon infrastructure, `control.h`, `common.h`, and various OMAP low-level PM interfaces such as `enable_off_mode` and CPU PM notifiers. OMAP3 save or restore logic also relies on external resume code and scratchpad conventions.

## Integration Points
Many other files use the control read or write helpers through `control.h`. OMAP3 suspend-resume code pairs this file’s control-context handling with `cm3xxx.c` CM-context handling. `display.c` uses control-module register definitions for DSI and camera pad mux configuration, and DT-driven clock-provider setup makes this file part of the clock init path too.

## Risks
The file is sensitive to exact register ordering and selection in save or restore paths. Missing a control register may only break resume under deep idle or off mode. The dual initialization paths through `scm_conf` syscon or direct MMIO also increase configuration complexity. Because several helpers are only meaningful on specific SoCs, calling them under the wrong configuration can silently do nothing or touch irrelevant registers.

## Test/Build Signals
There are no unit tests. Build signals are successful compilation across OMAP3, AM43xx, and DT-enabled builds. Runtime signals are correct control register access, successful resume from low-power states, and proper clock-provider registration for control-module clock nodes.
