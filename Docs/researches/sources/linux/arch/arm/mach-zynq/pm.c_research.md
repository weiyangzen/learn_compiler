# Research: sources/linux/arch/arm/mach-zynq/pm.c

## Purpose
- Enables Zynq DDR controller low-power behavior during late PM initialization.
- The main implementation entry points in this file are `zynq_pm_ioremap, zynq_pm_late_init`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `%s: no compatible node found for '%s'\n`.

## Important APIs/Data Structures
- Key C-visible routines are `zynq_pm_ioremap, zynq_pm_late_init`.
- Important structures or typed globals include `device_node`.
- Important constants/macros include `DDRC_CTRL_REG1_OFFS, DDRC_DRAM_PARAM_REG3_OFFS, DDRC_CLOCKSTOP_MASK, DDRC_SELFREFRESH_MASK`.

## Control Flow
- The implementation is organized around `zynq_pm_ioremap` and then fans out into `zynq_pm_late_init` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `%s: no compatible node found for '%s'\n`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/io.h, linux/of.h, linux/of_address.h, common.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `common.h`.

## Integration Points
- The file integrates with the rest of the platform through DT matching against `%s: no compatible node found for '%s'\n`.
- It also shares state or declarations with sibling files through `common.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_warn("%s: no compatible node found for '%s'\n", __func__,, pr_warn("%s: Unable to map DDRC IO memory.\n", __func__);` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
