# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v14_0.h

## Purpose
This header declares the shared SMU 14.0 service interface. It defines common register/aperture constants, DPM and power context structures, PCIe decode helpers, and exported routines for firmware setup, SMC tables, power limits, BACO, DPM, media power, resets, GPO, OD, and thermal alerts.

## Important APIs/Data Structures
- Constants: `FEATURE_MASK`, MP apertures, SMU14 firmware flag registers, `MAX_PCIE_CONF`, `SMU14_TOOL_SIZE`, and CTF offsets.
- PCIe helpers: `decoded_link_speed`, `decoded_link_width`, `DECODE_GEN_SPEED`, `DECODE_LANE_WIDTH`, and `SMU_V14_SOFT_FREQ_ROUND`.
- Context structs: `smu_14_0_max_sustainable_clocks`, `smu_14_0_dpm_tables`, `smu_14_0_dpm_context`, and `smu_14_0_power_context`.
- Exported helpers include `smu_v14_0_init_microcode`, `smu_v14_0_setup_pptable`, `smu_v14_0_set_power_limit`, `smu_v14_0_baco_enter`, `smu_v14_0_set_single_dpm_table`, `smu_v14_0_get_pptable_from_firmware`, and thermal alert controls.

## Control Flow
The header is declarative. SMU 14 board code calls these routines through its PPT function table during initialization, runtime DPM/power management, media block transitions, reset flows, and thermal interrupt setup.

## Dependencies
- Includes `amdgpu_smu.h`.
- Prototypes are conditional on `SWSMU_CODE_LAYER_L2` or `SWSMU_CODE_LAYER_L3`.
- Uses common SMU types, AMDGPU forced-performance levels, event types, and PowerPlay command enums.

## Integration Points
- Connects SMU 14 ASIC-specific PPT files to the common SMU control framework.
- PCIe decode arrays are shared by link-status reporting code.
- BACO, VCN/JPEG, GPO, and thermal alert helpers integrate with broader AMDGPU power and interrupt flows.

## Risks
- `FEATURE_MASK` is also defined in later version headers; duplicate macro definitions can cause warning or readability issues if headers are combined.
- Version-specific firmware flag register constants must be selected correctly for 14.0.0 versus other SMU14 variants.
- Decode macros assume validated PMFW index values.

## Test/Build Signals
- Compile/link coverage from SMU14 common implementation and board users validates prototypes.
- Runtime signals include successful firmware table loads, BACO state transitions, and thermal alert registration.
