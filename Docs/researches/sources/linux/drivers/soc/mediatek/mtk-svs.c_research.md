# Research: sources/linux/drivers/soc/mediatek/mtk-svs.c

## Purpose
This driver implements MediaTek SVS, a calibrated adaptive voltage scaling engine for selected MT8183, MT8186, MT8188, MT8192, and MT8195 SoCs. It reads SVS and thermal efuse data, initializes one or more SVS banks, lets the hardware compute voltage offsets, and applies the resulting voltages to OPP tables for CPU, CCI, and GPU devices.

## Important APIs/Data Structures
`struct svs_platform` owns the MMIO base, clock, reset, efuse arrays, register map, and per-SoC bank array. `struct svs_platform_data` binds compatible strings to bank tables, register maps, thermal coefficients, efuse parsers, and platform probe hooks. `struct svs_bank_pdata` is immutable per-bank calibration and hardware programming data, while `struct svs_bank` stores runtime OPP frequencies, default voltages, computed SVS voltages, temperature state, completion, regulator, and OPP device pointers. Key helpers include `svs_adjust_pm_opp_volts()`, `svs_set_bank_phase()`, `svs_start()`, `svs_get_efuse_data()`, and SoC-specific probe/efuse parsing callbacks.

## Control Flow
`svs_probe()` selects platform data from OF, creates `svs_platform`, runs the SoC-specific probe to attach CPU/CCI/GPU and thermal dependencies, reads `svs-calibration-data` and `t-calibration-data` NVMEM cells, parses efuses, validates and records OPP tables, enables the main clock, maps registers, requests the IRQ, and starts SVS. `svs_start()` runs INIT01 if supported, then INIT02, then monitor mode. The threaded ISR identifies the firing bank, saves phase register snapshots, extracts voltage results, clears/halts hardware for init phases, and calls `svs_adjust_pm_opp_volts()` to update OPP voltages. Suspend disables banks and restores default voltages; resume restarts the hardware sequence.

## Dependencies
The file depends on platform device/OF matching, NVMEM, OPP, regulators, clocks, resets, PM runtime, CPU device lookup, device links, cpuidle locking, thermal zones, debugfs, completions, spinlocks, and MMIO register access. Bank operation requires valid device-tree OPP tables and NVMEM cells; some banks also require named regulator supplies, thermal zones, and device nodes such as `thermal-sensor`, `cci`, or `gpu`.

## Integration Points
It integrates with CPU, CCI, and GPU performance scaling by adjusting `dev_pm_opp` voltages in place. It links to dependent devices with `device_link_add()` to ensure required thermal or OPP providers are bound. Optional debugfs entries under `svs` expose register dumps, status, and per-bank disable control. OF compatibles select the supported SoC layouts, while bank tables encode hardware register fields, efuse maps, and voltage limits.

## Risks
Bad efuse data, missing OPP entries, wrong OPP counts, absent thermal zones, or misdescribed device links cause probe failure or removal of monitor mode. Voltage programming is hardware-sensitive: wrong bank tables, limits, or temperature offsets can under- or over-voltage consumers. INIT01 temporarily disables OPPs and forces vboot, so failures must restore OPPs, PM runtime, regulators, and cpuidle state correctly. The ISR assumes a matching interrupt source and then adjusts OPP voltages outside the spinlock; incorrect interrupt decoding can push a bank into error and restore defaults.

## Test/Build Signals
Build coverage comes through the MediaTek SoC driver Kconfig/Makefile that selects this object for supported platforms. Probe logs reveal efuse, device-link, OPP, clock, IRQ, and SVS start failures. Runtime validation should check OPP table voltages before/after init, debugfs `dump` and `status`, suspend/resume restart, thermal-zone behavior, and absence of voltage adjustment errors during INIT02 and monitor interrupts.
