# Research: sources/linux/arch/arm/mach-zynq/slcr.c

## Purpose
- Wraps Zynq SLCR access, restart handling, CPU reset bits, and the shared reboot-status state used by SMP hotplug.
- The main implementation entry points in this file are `zynq_slcr_write, zynq_slcr_read, zynq_slcr_unlock, zynq_slcr_get_device_id, zynq_slcr_system_restart, zynq_slcr_cpu_start, and 4 more`, which anchor the machine-specific boot or power-management sequence.
- It is keyed to DT compatibles or registration strings such as `xlnx,zynq-slcr`.

## Important APIs/Data Structures
- Key C-visible routines are `zynq_slcr_write, zynq_slcr_read, zynq_slcr_unlock, zynq_slcr_get_device_id, zynq_slcr_system_restart, zynq_slcr_cpu_start, zynq_slcr_cpu_stop, zynq_slcr_cpu_state_read, and 2 more`.
- Important structures or typed globals include `regmap, notifier_block, device_node`.
- Important constants/macros include `SLCR_UNLOCK_OFFSET, SLCR_PS_RST_CTRL_OFFSET, SLCR_A9_CPU_RST_CTRL_OFFSET, SLCR_REBOOT_STATUS_OFFSET, SLCR_PSS_IDCODE, SLCR_L2C_RAM, SLCR_UNLOCK_MAGIC, SLCR_A9_CPU_CLKSTOP, and 3 more`.

## Control Flow
- The implementation is organized around `zynq_slcr_write` and then fans out into `zynq_slcr_read, zynq_slcr_unlock, zynq_slcr_get_device_id, zynq_slcr_system_restart, zynq_slcr_cpu_start, and 4 more` as initialization or state transitions continue.
- Device-tree matching or platform registration is anchored by `xlnx,zynq-slcr`, so incorrect compatibles would bypass this path entirely.

## Dependencies
- Direct header dependencies include `linux/io.h, linux/reboot.h, linux/mfd/syscon.h, linux/of_address.h, linux/regmap.h, common.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `common.h`.

## Integration Points
- The file integrates with the rest of the platform through DT matching against `xlnx,zynq-slcr`.
- It also shares state or declarations with sibling files through `common.h`.

## Risks
- This file hard-codes machine-specific addresses, compatibles, or reset/power sequencing, so DT drift or SoC integration changes can break boot, SMP, or suspend in ways that are difficult to diagnose.
- The presence of diagnostics such as `pr_err("%s: no slcr node found\n", __func__);, BUG();, and 2 more` shows that several failure paths are expected to come from missing DT nodes, mapping failures, or invalid runtime state.

## Test/Build Signals
- Runtime signal quality comes from embedded warnings/errors rather than a dedicated self-test harness in this file.
