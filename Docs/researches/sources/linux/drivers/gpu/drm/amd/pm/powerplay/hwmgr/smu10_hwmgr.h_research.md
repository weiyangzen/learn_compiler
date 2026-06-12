# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_hwmgr.h

## Purpose
`smu10_hwmgr.h` declares the private data model and constants for the SMU10/Raven PowerPlay hardware manager.

## Important APIs/data structures
- `struct smu10_hwmgr` stores backend state: DPM entries, clock-voltage tables, watermarks, power-gating state, GFX frequency limits, display counts, CC6 data, and fine-grain overdrive state.
- `struct smu10_power_state` is the backend-specific hardware power-state representation embedded through `pp_hw_power_state`.
- `struct smu10_voltage_dependency_table` and `struct smu10_clock_voltage_information` hold clock/voltage dependencies for DCEF, SOC, FCLK, MCLK, DISPCLK, DPPCLK, and PHYCLK.
- DPM, scoreboard, power-state flag, PCIe power-gating target, and UMD P-state constants define shared policy values.
- `smu10_init_function_pointers(struct pp_hwmgr *hwmgr)` is the public entry point for binding this backend.

## Control flow
The header itself has no runtime flow. Its structures are allocated and populated by `smu10_hwmgr.c`, then consumed through the `pp_hwmgr_func` callbacks registered by `smu10_init_function_pointers()`.

## Dependencies
It includes `hwmgr.h`, `smu10_inc.h`, `smu10_driver_if.h`, and `rv_ppsmc.h`. Those headers supply common hardware-manager types, SMU10 register definitions, SMU firmware table types such as `DpmClocks_t` and `Watermarks_t`, and SMC message constants.

## Integration points
The structures here are the shared contract between SMU10 implementation code and common PowerPlay interfaces. Display-manager, sysfs, sensor, and power-gating callbacks access fields in `struct smu10_hwmgr` after casting `hwmgr->backend`.

## Risks
This header centralizes many unit-sensitive fields, including clocks stored in MHz, 10 kHz, and kHz-derived forms. Misinterpreting those fields can cause incorrect SMU messages. Flexible-array allocation for `smu10_voltage_dependency_table` requires allocation helpers that account for `count`. Backend casts depend on the magic value used in `smu10_power_state`.

## Test/build signals
Build signals include mismatches with SMU firmware interface structures and missing register definitions from included generated headers. Runtime tests should verify backend allocation initializes every pointer freed by backend finalization and that `smu10_power_state` size matches `get_power_state_size()`.
