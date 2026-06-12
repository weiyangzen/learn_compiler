# Research: sources/linux/drivers/power/reset/nvmem-reboot-mode.c

## Purpose
Implements a reboot-mode provider that stores the selected reboot magic value in an NVMEM cell.

## Important APIs/Data Structures
Key functions are the NVMEM-backed reboot-mode write callback and probe function, plus a `struct reboot_mode_driver` embedded in private data. It uses `devm_reboot_mode_register` from `reboot-mode.c`.

## Control Flow
Probe obtains the configured NVMEM cell, initializes the reboot-mode driver with a write callback, and registers it. On reboot notification, the core maps the reboot command to a magic value and this provider writes that value into the NVMEM cell.

## Dependencies
Depends on OF, NVMEM consumer APIs, platform devices, and the reboot-mode core selected by `NVMEM_REBOOT_MODE`.

## Integration Points
It integrates arbitrary persistent storage cells with the generic reboot-mode command mechanism, allowing bootloaders or firmware to inspect the cell after reset.

## Risks
NVMEM cell size and endianness must match the bootloader contract. Failed writes happen during reboot notifier execution and may not be visible to users. Missing `mode-*` properties result in no useful reboot modes.

## Test/Build Signals
Build with `NVMEM_REBOOT_MODE` and reboot-mode core. Tests should register modes from DT, issue `reboot bootloader` or similar commands, and verify the expected magic appears in the NVMEM cell.
