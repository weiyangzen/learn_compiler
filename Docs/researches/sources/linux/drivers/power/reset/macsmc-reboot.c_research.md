# Research: sources/linux/drivers/power/reset/macsmc-reboot.c

## Purpose
Implements Apple SMC based reboot and poweroff handling, with optional NVMEM boot-stage/error-count bookkeeping.

## Important APIs/Data Structures
Important structures are `struct macsmc_reboot_nvmem`, `struct macsmc_reboot`, and `enum boot_stage`. Key functions include `nvmem_cell_get_u8`, `nvmem_cell_set_u8`, `macsmc_prepare_atomic`, `macsmc_power_off`, `macsmc_restart`, `macsmc_reboot_notify`, `macsmc_power_init_error_counts`, and `macsmc_reboot_probe`.

## Control Flow
Probe obtains the Mac SMC device, optional NVMEM cells, initializes boot-stage/error counters, and registers poweroff, restart, and reboot notifier callbacks. Handlers prepare the SMC for atomic access, send the SMC command for shutdown or reboot, and update boot-stage state around reboot notifications.

## Dependencies
Depends on the Apple Mac SMC MFD interface, NVMEM consumer APIs, platform devices, reboot/sys-off frameworks, and delays.

## Integration Points
Selected by `POWER_RESET_MACSMC`; it connects Apple platform management firmware to Linux reboot and poweroff paths and uses NVMEM to communicate boot progress across resets.

## Risks
SMC commands are firmware contracts and may fail late in shutdown. Optional NVMEM cells require careful missing-cell handling. Boot-stage accounting can be misleading if reboot notifiers are skipped during abrupt resets.

## Test/Build Signals
Build with `MFD_MACSMC`. Tests should cover probe with and without NVMEM cells, SMC poweroff/restart command paths, reboot notifier updates, and error handling for failed SMC transactions.
