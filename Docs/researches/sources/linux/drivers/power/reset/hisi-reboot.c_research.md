# Research: sources/linux/drivers/power/reset/hisi-reboot.c

## Purpose
Provides Hisilicon SoC restart support using a memory-mapped reboot register.

## Important APIs/Data Structures
Important globals are `base` and `reboot_offset`. Main functions are `hisi_restart_handler`, `hisi_reboot_probe`, the OF match table, and `hisi_reboot_driver`.

## Control Flow
Probe maps the reboot register block from device-tree, reads any offset data, stores global state, and registers a restart notifier. On restart, the handler writes the reboot command and flushes/delays as needed.

## Dependencies
Depends on Hisilicon architecture selection, OF address mapping, MMIO, delay helpers, and restart notifier APIs.

## Integration Points
Built by `POWER_RESET_HISI`; it plugs Hisilicon board restart into the generic restart notifier chain.

## Risks
Global state implies only one controller instance. A bad offset or missing mapping prevents reboot. The handler should not return in normal operation, so failures are hard to diagnose after reboot is requested.

## Test/Build Signals
Build under `ARCH_HISI`. Runtime tests should verify probe on supported DT, notifier registration, and actual reset register writes during reboot.
