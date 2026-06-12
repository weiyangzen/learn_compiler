# Research: sources/linux/sound/soc/intel/avs/core.c

## Purpose
Implements the main Intel AVS PCI driver: HDA bus setup, codec probing, IRQ routing, firmware boot scheduling, board registration, power management, and PCI ID/spec tables.

## Important APIs/data structures
Important APIs/data include module params `pgctl_mask` and `cgctl_mask`, HDA gating helpers, bus/chip/codec probe helpers, stream IRQ update functions, dual IRQ handlers for HDA streams and DSP IPC, `avs_bus_init()`, PCI probe/remove/shutdown, PM callbacks, `avs_spec`/`avs_hipc_spec`/`avs_sram_spec` tables, and `avs_ids`.

## Control flow
PCI probe checks Intel DSP ownership, enables the PCI device, initializes AVS/HDA bus state and IPC, maps BARs, parses capabilities, initializes streams, requests shared IRQ handlers, initializes i915 display audio integration, then schedules `probe_work`. Probe work powers display, initializes the HDA controller, probes codecs, enables PP capabilities, initializes debugfs, first-boots firmware, acquires NHLT, registers all boards, and enables runtime PM. Remove/shutdown reverse those resources. PM paths either standby with low-power paths active or fully block IPC, disable interrupts, power down DSP, reset HDA, and reboot firmware on resume.

## Dependencies
Depends on PCI, ACPI/NHLT, HDA core/ext bus, HDA codecs, i915 audio component, AVS IPC/firmware/board/debug helpers, and platform-specific ops tables.

## Integration points
This file is the top-level integration point for all listed AVS files: it creates `avs_dev`, invokes `avs_dsp_first_boot_firmware()`, calls `avs_register_all_boards()`, routes interrupts into `cnl.c`/other ops, and exposes specs consumed by loader/IPC/debug logic.

## Risks
Resource ordering is critical: async probe work, codec lifetime, shared IRQ masking/unmasking, and runtime PM transitions can race if teardown misses a cancellation or IPC block. Spec table mistakes can choose wrong HIPC registers, firmware version requirements, or loader operations for a PCI ID.

## Test/build signals
Build signals are PCI driver registration and firmware declarations. Runtime signals include codec probe logs, firmware boot status, board/card registration, IRQ activity, suspend/resume success, and absence of IPC recovery loops.
