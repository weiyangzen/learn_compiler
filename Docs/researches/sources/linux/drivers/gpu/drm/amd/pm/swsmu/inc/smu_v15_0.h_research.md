# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v15_0.h

## Purpose
This header declares the shared SMU 15.0 interface. It extends the common SMU version pattern with SMU15 driver-interface version constants, DPM context structures including GL2 clock support, and exported helpers for firmware setup, power limits, BACO, DPM, media, PMFW table retrieval, overdrive, and thermal alerts.

## Important APIs/Data Structures
- Version constants: `SMU15_DRIVER_IF_VERSION_INV`, `SMU15_DRIVER_IF_VERSION_SMU_V15_0`, and `SMU15_DRIVER_IF_VERSION_SMU_V15_0_8`.
- Constants: MP apertures, firmware flag and public-control registers, `MAX_PCIE_CONF`, `SMU15_TOOL_SIZE`, and CTF offsets.
- PCIe decode declarations: `decoded_link_speed`, `decoded_link_width`, `DECODE_GEN_SPEED`, and `DECODE_LANE_WIDTH`.
- Context structs: `smu_15_0_max_sustainable_clocks`, `smu_15_0_dpm_tables`, `smu_15_0_dpm_context`, and `smu_15_0_power_context`.
- DPM tables include `gl2_table` in addition to the usual graphics, memory, media, display, fabric, and PCIe tables.

## Control Flow
The header provides declarations used by SMU15 board code. The expected flow is common SMU init, firmware version/interface check, SMC table setup, PMFW PPT retrieval, feature and DPM configuration, then runtime power/media/reset/OD operations through the installed PPT function table.

## Dependencies
- Includes `amdgpu_smu.h`.
- Prototypes are gated by `SWSMU_CODE_LAYER_L2` or `SWSMU_CODE_LAYER_L3`.
- Uses common types such as `smu_context`, `smu_clk_type`, `smu_dpm_table`, `smu_event_type`, and overdrive command enums.

## Integration Points
- Pairs with SMU 15 PMFW/PPSMC versioned headers such as `smu_v15_0_8_pmfw.h` and `smu_v15_0_8_ppsmc.h`.
- The driver-interface version constants are used by firmware compatibility checks.
- GL2 DPM support integrates newer clock domains into common DPM handling.

## Risks
- `FEATURE_MASK` is defined twice in this header, which is harmless only if identical but can confuse future edits.
- SMU15 firmware-interface versions must be checked precisely; using the wrong PMFW table schema can break metrics/PPT parsing.
- The power-state enum names use lowercase `smu_15_0_POWER_STATE__*`, unlike earlier uppercase version prefixes, which can trip pattern-based changes.

## Test/Build Signals
- Compile/link coverage comes from SMU15 common implementation and board PPT users.
- Runtime validation should include firmware interface version checks and successful PMFW table retrieval.
