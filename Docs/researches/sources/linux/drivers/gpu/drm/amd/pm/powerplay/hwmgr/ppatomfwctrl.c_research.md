# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomfwctrl.c

## Purpose

`ppatomfwctrl.c` implements newer Atom firmware control helpers for PowerPlay, mainly for SMU9/SMU11-era firmware tables. It reads Atom firmware data tables, executes Atom firmware command tables, and copies voltage, PLL, AVFS, GPIO, boot clock, and SMC DPM information into driver-owned structures.

## Important APIs/Data Structures

- Internal helpers:
  - `pp_atomfwctrl_lookup_voltage_type_v4()` scans variable-sized voltage objects by type/mode.
  - `pp_atomfwctrl_get_voltage_info_table()` fetches `voltageobject_info`.
  - `pp_atomfwctrl_copy_vbios_bootup_values_3_1()` and `_3_2()` copy revision-specific firmware boot values and query additional clocks by ID.
- Public APIs:
  - `pp_atomfwctrl_is_voltage_controlled_by_gpio_v4()`
  - `pp_atomfwctrl_get_voltage_table_v4()`
  - `pp_atomfwctrl_get_gpu_pll_dividers_vega10()`
  - `pp_atomfwctrl_get_avfs_information()`
  - `pp_atomfwctrl_get_gpio_information()`
  - `pp_atomfwctrl_get_clk_information_by_clkid()`
  - `pp_atomfwctrl_get_vbios_bootup_values()`
  - `pp_atomfwctrl_get_smc_dpm_information()`

## Control Flow

Voltage helpers fetch the firmware voltage object table, scan from the first voltage object to the table size boundary using each object's `object_size`, and either report presence or copy GPIO LUT/SVID2 fields into `pp_atomfwctrl_voltage_table`.

PLL and clock helpers execute Atom command tables. `pp_atomfwctrl_get_gpu_pll_dividers_vega10()` sends a clock type/value to `computegpuclockparam` and decodes DFS divider, feedback multiplier, spread-spectrum multiplier, slew fraction, and enable flag. `pp_atomfwctrl_get_clk_information_by_clkid()` sends a clock ID/syspll ID command to `getsmuclockinfo` and converts Hz output to 10 kHz.

AVFS information fetches `asic_profiling_info`, reads the common header revision, and copies either v4.1 or v4.2 fields into a unified output structure. The v4.1 path explicitly zeroes ACG-specific fields that are only available in v4.2.

Boot value lookup fetches `firmwareinfo`, accepts format 3 content 1 or 2, copies base boot clocks/voltages/cooling ID, then queries additional clock frequencies by clock ID. SMC DPM information fetches `smc_dpm_info` v4.1 and copies I2C, VR mapping, telemetry, GPIO, LED, spread-spectrum, and extra VR2 address fields.

## Dependencies

- Includes `ppatomfwctrl.h`, `atomfirmware.h`, `atom.h`, and `pp_debug.h`.
- Uses `GetIndexIntoMasterDataTable()` and `GetIndexIntoMasterCmdTable()` macros from the header to index Atom firmware master tables.
- Depends on `smu_atom_get_data_table()` and `amdgpu_atom_execute_table()` through `hwmgr->adev`.
- Uses little-endian conversion helpers and firmware structures such as `atom_voltage_objects_info_v4_1`, `compute_gpu_clock_*_v1_8`, `atom_asic_profiling_info_v4_1/v4_2`, `atom_smu_info_v3_1`, `atom_firmware_info_v3_1/v3_2`, and `atom_smc_dpm_info_v4_1`.

## Integration Points

This file is the firmware-table counterpart to `ppatomctrl.c` for newer Atom firmware layouts. ASIC hardware managers call it to obtain SMU-facing voltage control metadata, PLL dividers, AVFS coefficients, boot frequencies, and DPM board parameters. Its public structures are declared in `ppatomfwctrl.h`.

## Risks

- Voltage object scanning trusts firmware `object_size`; a zero or corrupt object size could cause an infinite loop or invalid access.
- `pp_atomfwctrl_get_voltage_table_v4()` validates GPIO LUT count but not SVID2 object size before reading SVID2 fields.
- Several copied SMC DPM fields are assigned without endian conversion despite some being 16-bit values; correctness depends on firmware struct definitions and platform assumptions.
- Boot copy helpers do not initialize every field before conditional clock queries. If a query fails, some fields may retain prior caller-provided contents unless the caller zeroed the output.
- AVFS v4.2 code mixes `profile` and `profile_v4_2` for one PHYCLK field; this is likely harmless if the prefix layout is shared, but it is fragile.
- Unsupported firmware revisions return `-EINVAL`, so callers need fallback paths for boards with unexpected table revisions.

## Test/Build Signals

- Kernel build should validate firmware struct names, table member names, and command table indexes.
- Tests with synthetic firmware tables should cover missing tables, unsupported revisions, GPIO LUT count overflow, unsupported voltage modes, command table failures, and clock-query failures.
- Endian-sensitive tests should verify 16-bit and 32-bit SMC DPM/profiling fields on non-little-endian configurations if supported.
- Runtime validation should compare returned boot clocks and PLL dividers against known VBIOS/SMU values for representative SMU9 and SMU11 boards.
