# Research: sources/linux/drivers/gpu/drm/amd/include/kgd_pp_interface.h

## Purpose
This header defines the power-management and SMU-facing interface used by AMDGPU components. It collects power profile enums, clock and sensor identifiers, callback operations, metrics schemas, and temperature/partition metrics structures.

## Important APIs/Data Structures
Important enums include DPM forced levels, PM state types, VCE levels, fan control modes, clock types, sensor IDs, power profiles, overdrive table commands, hardware-monitor temperature IDs, MP1/DF states, power-limit levels, XGMI PLPD modes, and PM policy values. `struct amd_pm_funcs` is the main callback table, covering power-state transitions, sysfs fan/clock/profile controls, firmware loading, power/clock gating, display clock coordination, SMU I2C, metrics retrieval, BACO/reset features, XGMI state, watermarks, and RLC notifications. The file also defines multiple versioned `gpu_metrics_v*` structures, metric attribute encoding macros, XCP metrics, PM metrics, board/baseboard temperature metrics, and partition metrics.

## Control Flow
The file is declarative. Runtime control flow is callback-driven: AMDGPU, display code, sysfs/debugfs handlers, and SMU/DPM implementations exchange requests through `amd_pm_funcs`, while metrics readers interpret versioned metrics tables using the headers and attribute metadata defined here.

## Dependencies
The header references external `amdgpu_ip_block_version` declarations for PP/SMU IP blocks and forward-declares several display and clock structures. It relies on common kernel/driver integer types and on implementation files to provide the actual callback functions and metrics payloads.

## Integration Points
Integration points include sysfs power-management controls, hwmon sensors, display clock and watermark programming, SMU firmware loading, clock/power gating, overdrive, fan control, power caps, GPU metrics export, XCP/partition metrics, board/baseboard temperature reporting, BACO reset support, and XGMI policy.

## Risks
This is a broad ABI-like internal contract. Adding or reordering enum values or metrics fields can break users that assume specific IDs or versioned layouts. The many versioned metrics structs require callers to check table version/size before reading fields. Callback pointers may be optional depending on ASIC/SMU generation, so call sites must handle missing support. Units and scaling differ across fields, making incorrect sensor interpretation a practical risk.

## Test/Build Signals
Build coverage verifies callback signatures and structure visibility. Runtime signals include sysfs and hwmon reads/writes, fan and clock controls, power-profile switching, display clock validation, SMU firmware load, power-limit setting, GPU metrics export across supported versions, temperature metrics retrieval, XGMI policy changes, and suspend/resume or reset paths that exercise power-state callbacks.
