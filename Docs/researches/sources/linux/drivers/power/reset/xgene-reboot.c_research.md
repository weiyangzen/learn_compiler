# Research: sources/linux/drivers/power/reset/xgene-reboot.c

## Purpose
Implements AppliedMicro X-Gene restart via memory-mapped reboot registers.

## Important APIs/Data Structures
`struct xgene_reboot_context` stores mapped base and device data. Important functions are `xgene_restart_handler`, `xgene_reboot_probe`, the OF match table, and built-in platform driver.

## Control Flow
Probe maps the reboot controller resource, stores context, and registers a managed high-priority restart sys-off handler. The handler writes the SoC reset command and waits for reset.

## Dependencies
Depends on ARM64, OF address mapping, platform devices, MMIO, delays, and sys-off restart handling.

## Integration Points
Selected by `POWER_RESET_XGENE`; it provides generic reboot integration for X-Gene systems.

## Risks
Register addresses and reset values are SoC-specific. If the mapped resource is wrong, restart fails after the system has committed to reboot. The handler assumes MMIO remains accessible late in shutdown.

## Test/Build Signals
Build under ARM64. Runtime tests should probe supported DT, confirm sys-off registration priority, and verify full reboot on X-Gene hardware.
