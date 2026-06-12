# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ppatomctrl.c

## Purpose

`ppatomctrl.c` implements legacy AtomBIOS control helpers for AMD PowerPlay. It reads BIOS data tables, executes AtomBIOS command tables, converts little-endian firmware fields into driver-native structures, and exposes helper routines for clocks, voltages, spread spectrum, eFuse, memory timings, AVFS, leakage, and GPIO pin assignments.

## Important APIs/Data Structures

- Internal helpers:
  - `atomctrl_retrieve_ac_timing()` and `atomctrl_set_mc_reg_address_table()` parse VRAM timing register blocks into `pp_atomctrl_mc_reg_table`.
  - `get_voltage_info_table()` returns the VoltageObjectInfo table.
  - `atomctrl_lookup_voltage_type_v3()` scans V3 voltage objects by type/mode.
  - `asic_internal_ss_get_ss_table()` and `asic_internal_ss_get_ss_asignment()` read spread-spectrum assignments.
- Public API families:
  - MC timing: `atomctrl_initialize_mc_reg_table()`, `atomctrl_initialize_mc_reg_table_v2_2()`, `atomctrl_set_engine_dram_timings_rv770()`, `atomctrl_set_ac_timing_ai()`.
  - PLL/divider helpers: memory PLL for SI/VI/AI, engine PLL for Kong/VI/AI, DFS PLL for VI, reference clock and MPLL reference clock.
  - Voltage helpers: GPIO voltage table lookup, EVV voltage lookup, SVI2 info, leakage ID and leakage-based VDDC/VDDCI lookup, voltage range.
  - Firmware data helpers: SMC SCLK range table, VDDC shared rail, AVFS information, EDC leakage offset/table.
  - GPIO and spread spectrum helpers.

## Control Flow

Most functions follow one of two patterns. Data-table functions call `smu_atom_get_data_table()` with a `GetIndexIntoMasterTable(DATA, ...)` index, validate the returned pointer and revision/size fields where needed, then copy fields into a PowerPlay structure. Command-table functions populate an AtomBIOS parameter structure, call `amdgpu_atom_execute_table()` with a `GetIndexIntoMasterTable(COMMAND, ...)` index, then decode the same parameter buffer as output on success.

Memory timing initialization fetches `VRAM_Info`, validates module index and table revision, reads the register index table into address metadata, then walks memory setting data blocks until `END_OF_REG_DATA_BLOCK` while collecting ranges that match the requested VRAM module.

Voltage table lookup obtains VoltageObjectInfo V3.1, scans variable-sized voltage objects until the structure-size boundary, and copies either GPIO LUT values or SVID2 metadata depending on the specific helper. EVV helpers execute `GetVoltageInfo`; the generic EVV helper first finds a matching virtual voltage ID in `hwmgr->dyn_state.vddc_dependency_on_sclk`.

AVFS/leakage helpers fetch ASIC profiling data and copy revision-specific fields. Spread-spectrum helpers fetch ASIC internal SS info, scan assignments by clock source and target range, and normalize the rate for newer table revisions.

## Dependencies

- Includes `pp_debug.h`, `atom.h`, `ppatomctrl.h`, `atombios.h`, and `cgs_common.h`.
- Uses `struct pp_hwmgr` and `hwmgr->adev` to access AtomBIOS context and SMU data tables.
- Uses AtomBIOS structures and constants such as `ATOM_VRAM_INFO_HEADER_V2_1`, `ATOM_VOLTAGE_OBJECT_INFO_V3_1`, `COMPUTE_MEMORY_CLOCK_PARAM_PARAMETERS_*`, `GET_VOLTAGE_INFO_INPUT_PARAMETER_*`, and many table IDs.
- Uses Linux helpers such as endian conversion macros, `udelay`, `memset`, `pr_err`, `pr_debug`, and errno values.

## Integration Points

This file is a compatibility layer between PowerPlay policy code and AtomBIOS firmware contracts. Its outputs populate the structures declared in `ppatomctrl.h`, which downstream ASIC-specific hardware managers use to program clocks, voltages, memory controller registers, spread spectrum, and AVFS/leakage behavior. It also integrates with `amdgpu_atom_execute_table()` for firmware-computed parameters.

## Risks

- Many routines trust BIOS-provided offsets, counts, and object sizes after minimal validation. Malformed tables can cause out-of-bounds reads or incorrect pointer arithmetic.
- `atomctrl_get_smc_sclk_range_table()` copies `ucSclkEntryNum` entries into a fixed `MAX_SCLK_RANGE` array without checking the count.
- `atomctrl_get_svi2_info()` does not check whether `atomctrl_lookup_voltage_type_v3()` returned null before dereferencing the voltage object.
- `atomctrl_read_efuse()` assumes `end_index >= start_index`; otherwise arithmetic underflows and mask/length calculations become invalid.
- `get_edc_leakage_table()` computes `table_address += offset` but returns `temp`, so `atomctrl_get_edc_leakage_table()` appears to copy from the base table rather than the offset table.
- Several functions return `-1` instead of a specific errno, so callers need to handle mixed negative conventions.
- Some copied fields, such as EDC leakage values, are not endian-converted in this file.

## Test/Build Signals

- Kernel build should verify all AtomBIOS structure names, command IDs, and function prototypes match the included firmware headers.
- Test fixtures with synthetic BIOS tables should cover valid and missing data tables, revision mismatches, excessive counts, missing voltage objects, and malformed object sizes.
- Command-table integration tests should confirm successful `amdgpu_atom_execute_table()` paths populate driver structures and failure paths zero or preserve outputs as intended.
- Static analysis is useful for pointer arithmetic, unchecked counts, and null-dereference risks around BIOS table parsing.
