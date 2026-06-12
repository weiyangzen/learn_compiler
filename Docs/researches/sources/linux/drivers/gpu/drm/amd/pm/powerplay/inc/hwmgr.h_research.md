# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/hwmgr.h

## Purpose

`hwmgr.h` defines the central PowerPlay hardware-manager contract used by AMDGPU power management. It describes the shared `pp_hwmgr` object, ASIC-specific hardware manager operations, SMU manager operations, PPTable parser hooks, clock/voltage dependency records, thermal/fan metadata, and lifecycle entry points for initialization, suspend/resume, and task handling.

## Important APIs/data structures

- `struct pp_hwmgr` is the main runtime state holder. It carries device identity, PPTable pointers, SMU and hardware-manager function tables, dynamic state information, thermal controller state, power-state pointers, DPM state, workload policy, overdrive and power-limit state, and delayed software CTF work.
- `struct pp_hwmgr_func` is the largest API surface. It is a per-ASIC vtable for backend setup, DPM enable/disable, power-state selection, clock queries, fan control, thermal control, display clock requests, sensor reads, overdrive, feature masks, BACO, MP1 state, XGMI, I2C access, GPU metrics, and GFX state changes.
- `struct pp_smumgr_func` is the SMU-side vtable. It covers SMU init/fini, firmware load, message sending, PPTable upload/download, SMC table updates, thermal AVFS, DPM table population, SMC table manager access, and stop operations.
- `struct pp_table_func` abstracts PPTable initialization and VCE state extraction.
- Clock/voltage dependency records include generic, UVD, VCE, SAMU, ACP, phase-shedding, leakage, and valid-clock arrays. These structures use flexible arrays and are intended to mirror variable-length BIOS or PPTable data.
- `struct phm_ppt_v1_information`, `phm_ppt_v2_information`, and `phm_ppt_v3_information` represent progressively newer PPTable interpretation results.
- `struct pp_thermal_controller_info`, `pp_fan_info`, and `pp_advance_fan_control_parameters` capture fan, PWM/RPM limits, zero-RPM settings, target temperatures, acoustic limits, and sensor gains.
- Exported prototypes include `hwmgr_early_init`, `hwmgr_sw_init`, `hwmgr_sw_fini`, `hwmgr_hw_init`, `hwmgr_hw_fini`, `hwmgr_suspend`, `hwmgr_resume`, `hwmgr_handle_task`, and ASIC setup functions such as `smu7_init_function_pointers`, `smu8_init_function_pointers`, `vega12_hwmgr_init`, and `vega20_hwmgr_init`.

## Control flow

The header has no executable control flow, but it defines the dispatch model. Generic PowerPlay code initializes a `pp_hwmgr`, selects ASIC-specific function pointers, loads or parses PPTable data into the `phm_*` structures, starts the SMU through `pp_smumgr_func`, and then routes runtime tasks through `hwmgr_handle_task` and the `pp_hwmgr_func` vtable. Power-state transitions use `phm_set_power_state_input` and `pp_power_state` pointers, while display, fan, thermal, overdrive, and sensor requests become specific vtable calls.

## Dependencies

The header includes Linux `seq_file.h` plus local PowerPlay headers `amd_powerplay.h`, `hardwaremanager.h`, `hwmgr_ppt.h`, `ppatomctrl.h`, `power_state.h`, and `smu_helper.h`. It also relies on kernel types and types declared by those local headers, including mutexes, delayed work, AMD display configuration records, VCE states, clock-level structures, DPM enums, and PPTable schema types.

## Integration points

This file is the main integration point between common AMDGPU power-management code and ASIC-specific implementations. ASIC backends fill `pp_hwmgr_func`; SMU implementations fill `pp_smumgr_func`; PPTable parsers fill `pp_table_func` and the `phm_ppt_*` structures; display and multimedia clients use clock, watermark, and powergate callbacks; user-facing sysfs/debug paths can use clock-level, sensor, overdrive, feature-mask, power-limit, and GPU-metrics callbacks.

## Risks

Function-pointer contracts are broad and sparse, so missing or mismatched callbacks can produce runtime failures far from initialization. Many PPTable and dependency tables use flexible arrays or pointer-owned memory, making count validation and lifetime management critical. Some structures expose duplicate or suspicious fields, such as repeated `thermal_avfs_enable` in `pp_smumgr_func` and repeated default target fields in `phm_tdp_table`, which may be intentional ABI baggage but are easy to mishandle. Unit conventions vary across members, including MHz, millivolts, centigrade fractions, PWM percentages, and raw register values.

## Test/build signals

Build coverage should compile every backend that includes this header, because the compiler checks vtable member names and prototype compatibility. Runtime smoke signals include successful `hwmgr_*` lifecycle transitions, SMU message completion, PPTable parsing, DPM enablement, fan/thermal sensor reads, clock-level output, suspend/resume, and ASIC-specific initialization through `smu7`, `smu8`, `vega12`, or `vega20` setup functions.
