# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0.h

## Purpose
This header declares the shared SMU 13.0 service layer. It provides common MMIO constants, DPM/power context structures, PCIe decode helpers, Q10 conversion helpers, and a broad set of exported operations for firmware, SMC tables, power limits, thermal alerts, BACO, DPM, media, resets, GPO, WBRF, and interrupts.

## Important APIs/Data Structures
- Constants: `SMU13_MODE1_RESET_WAIT_TIME_IN_MS`, MP apertures, firmware flag addresses, `SMU13_TOOL_SIZE`, `MAX_PCIE_CONF`, CTF offsets, and `SMU_V13_SOFT_FREQ_ROUND`.
- Decode helpers: `pmfw_decoded_link_speed`, `pmfw_decoded_link_width`, `DECODE_GEN_SPEED`, and `DECODE_LANE_WIDTH`.
- Context structs: `smu_13_0_max_sustainable_clocks`, `smu_13_0_dpm_tables`, `smu_13_0_dpm_context`, and `smu_13_0_power_context`.
- Exported helpers cover microcode, PPT setup, feature masks, power limits, fan/thermal, XGMI, BACO, DPM tables, PCIe status, media block power, resets, WBRF exclusion ranges, and custom OD reset.

## Control Flow
Board-specific SMU 13 PPT files install their mappings and use these declarations to run the common init sequence: microcode load, table allocation, table location notification, feature enablement, DPM table setup, and runtime control operations. Event and interrupt helpers connect PMFW events back into driver work handlers.

## Dependencies
- Includes `amdgpu_smu.h`.
- Prototypes are gated by `SWSMU_CODE_LAYER_L2` or `SWSMU_CODE_LAYER_L3`.
- Uses shared AMDGPU/SMU types such as `smu_context`, `smu_clk_type`, `smu_dpm_table`, `smu_event_type`, and `freq_band_range`.

## Integration Points
- Consumed by SMU 13 board implementations and by common AMDGPU power-management paths.
- PCIe decode arrays are defined elsewhere and used by link reporting paths.
- WBRF exclusion, GPO, IMU power-up, and PMFW-state helpers integrate newer platform and firmware coordination features.

## Risks
- The large common interface is sensitive to firmware generation differences; callers must choose the right helper for the ASIC and firmware revision.
- DPM context contains capability and board-voltage fields that must be initialized before runtime policy decisions.
- PCIe decode macros assume indexes are within the arrays defined elsewhere.

## Test/Build Signals
- Compile/link coverage comes from SMU 13 common implementation and board PPT users.
- Runtime validation is visible through successful PMFW table transfers, event waits, DPM limit changes, and interrupt work.
