# Research: sources/linux/drivers/memory/emif.c

## Purpose
This is the TI EMIF SDRAM controller driver for EMIF4D/EMIF4D5 systems. It configures LPDDR2 controller policy, initializes ZQ calibration and temperature alert handling, manages low-power mode errata workarounds, parses platform data or device tree memory descriptions, and exposes debugfs views of cached register state and MR4 temperature.

## Important APIs/Data Structures
`struct emif_data` is the per-controller state: MMIO base, platform data, DDR node, temperature level, low-power mode, duplicate status, register cache pointers, and debugfs root. Shared globals `emif1`, `device_list`, and `emif_lock` coordinate duplicate EMIF instances and frequency/temperature updates. Key helpers compute controller values: `get_pwr_mgmt_ctrl()`, `get_zq_config_reg()`, `get_temp_alert_config()`, `get_addressing_table()`, and `setup_temperature_sensitive_regs()`.

## Control Flow
Probe obtains memory details from OF or platform data, adds the EMIF to the global list, maps registers, gets the IRQ, runs one-time settings, initializes debugfs, clears interrupts, and requests a threaded IRQ. One-time setup chooses low-power timeouts, writes ZQ and temperature alert configuration, reads MR4, and programs IntelliPHY shadow registers. Interrupt handling clears SYS/LL status, processes temperature alerts immediately when temperature rises, and wakes the threaded handler for shutdown or derating on temperature decrease. Shutdown disables and clears interrupts.

## Dependencies
The driver depends on `emif.h` register definitions, JEDEC LPDDR2 tables from `jedec_ddr.h`, OF parsing helpers from `of_memory.h`, platform data from `<linux/platform_data/emif_plat.h>`, debugfs, reboot/poweroff APIs, IRQs, and MMIO accessors.

## Integration Points
Device-tree compatibles are `ti,emif-4d` and `ti,emif-4d5`; DDR geometry is referenced through `device-handle`. It uses `of_get_ddr_timings()` and `of_get_min_tck()` for timing data and falls back to JEDEC defaults. Debugfs files appear under a directory named after the device.

## Risks
The driver has global assumptions around `emif1` and duplicate DDR geometry. Temperature handling can trigger kernel poweroff/restart for unsupported extended-temperature parts. Low-power settings carry silicon errata workarounds, so changing defaults can affect stability. Several frequency-change hooks are TODOs, leaving register caches prepared but not fully tied to a clock framework.

## Test/Build Signals
Build should cover OF and non-OF platform-data paths. Runtime signals include successful probe, debugfs `regcache_dump` and `mr4`, interrupt registration, correct behavior for LPDDR2 temperature alerts, and no regressions in suspend/shutdown interrupt clearing.
