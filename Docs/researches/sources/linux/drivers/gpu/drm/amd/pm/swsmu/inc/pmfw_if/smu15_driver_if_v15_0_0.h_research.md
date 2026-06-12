# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu15_driver_if_v15_0_0.h

## Purpose
- Defines the SMU 15.0.0 driver interface table ABI for a Medusa-generation APU path.
- Covers display/watermark payloads, custom DPM coefficients, DPM clock exposure, SMU metrics, ISP tile selection, workload bits, and the table IDs used by firmware transfer messages.

## Important APIs/Data Structures
- `Watermarks_t`, `CustomDpmSettings_t`, `DpmClocks_t`, and `SmuMetrics_t` are the major driver/PMFW table payloads.
- DPM sizing macros define eight levels for display, SOC, VCN, VPE, FCLK, and four memory pstates.
- `SmuMetrics_t` includes NPU/AIE-specific telemetry in addition to CPU/GFX/SOC/VCN/VPE clocks, power, bandwidth, residency, and throttle counters.
- `TABLE_BIOS_IF`, `TABLE_WATERMARKS`, `TABLE_CUSTOM_DPM`, `TABLE_DPMCLOCKS`, and `TABLE_SMU_METRICS` are the transfer selectors.

## Control Flow
- No code executes here; the table definitions are used when the driver prepares DRAM-backed payloads and asks PMFW to read or write them.
- Clock policy data flows driver/VBIOS to PMFW through DPM and custom DPM tables.
- Telemetry flows PMFW to driver through `TABLE_SMU_METRICS`, with `MetricsCounter` marking updates.

## Dependencies
- Requires fixed-width integer typedefs from the including kernel context.
- Must match the PMFW firmware interface exactly, including array counts, field order, and table ID values.
- Paired with `smu_v15_0_0_pmfw.h` for feature status and `smu_v15_0_0_ppsmc.h` for mailbox message IDs.

## Integration Points
- Used by AMDGPU SMU 15.0.0 code to negotiate DPM clocks, display behavior, metrics, VCN/VPE control, and workload policy.
- The `TABLE_WATERMARKS` comment notes it should no longer be used for Medusa generation, which is a compatibility signal for display integration.
- Workload and ISP tile constants are direct arguments to policy and power-gating message paths.

## Risks
- Treating the watermark table as active despite the Medusa comment can preserve obsolete behavior in new code.
- NPU/AIE metric additions mean code copied from SMU 14.x can mislabel telemetry.
- Firmware table ABI changes require coordinated updates in both driver and PMFW; compile success alone does not validate layout compatibility.

## Test/Build Signals
- Build success covers header inclusion by SMU 15.0.0 code.
- Runtime signals include successful metrics transfer, sane NPU/AIE and VPE telemetry, correct DPM clock level counts, and absence of PMFW table-transfer errors.
- Regression tests should cover driver interface version checks, DPM clock reads, metrics reads, workload policy changes, and VCN/VPE power transitions.
