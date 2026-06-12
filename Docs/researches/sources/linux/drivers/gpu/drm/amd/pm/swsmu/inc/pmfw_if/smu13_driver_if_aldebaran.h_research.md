# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu13_driver_if_aldebaran.h

## Purpose
- Defines the SMU13 PMFW driver interface for Aldebaran-class accelerators.
- Captures the power-play table, feature bits, throttler IDs, I2C request ABI, DPM descriptors, metrics, AVFS debug data, ECC data, and table IDs used by the Aldebaran SMU manager.
- Declares the family-specific interface version as `SMU13_DRIVER_IF_VERSION_ALDE`.

## Important APIs/Data Structures
- Feature macros cover data calculations, DPM for GFX/UCLK/SOC/FCLK/LCLK/XGMI/VCN, deep-sleep controls, GFX spread spectrum, power/current/thermal controls, XGMI per-link power down, clock gating, DF C-state, and EDC.
- `PPTable_t` is the central power-play contract: version, feature enablement, socket/TDC/temperature limits, DPM descriptors, clock tables for VCLK/DCLK/SOC/LCLK/UCLK/FCLK/XGMI, fan/thermal policies where applicable, and reserved MMHUB padding.
- `DpmDescriptor_t`, `PPCLK_e`, `GfxclkSrc_e`, and `UCLK_DPM_MODE_e` encode clock-domain capabilities and policy choices.
- `I2cControllerConfig_t`, `SwI2cRequest_t`, and `SwI2cRequestExternal_t` provide the bounded software I2C command protocol.
- `DriverSmuConfig_t`, `SmuMetrics_t`, `AvfsDebugTable_t`, `EccInfo_t`, `EccInfo_V2_t`, and `EccInfoTable_t` expose runtime configuration, telemetry, AVFS diagnostics, and memory-error information.
- `TABLE_*` constants identify transferable PMFW tables, while `TABLE_TRANSFER_*` constants identify transfer status.

## Control Flow
- This header does not execute code; it specifies the payloads for SMU table transfers and the constants used by SMU messages.
- Boot/configuration flow transfers `TABLE_PPTABLE` so firmware can enable features, DPM domains, thermal/current limits, and board-specific policies.
- Runtime telemetry flow reads `TABLE_SMU_METRICS`, while driver tuning writes `TABLE_DRIVER_SMU_CONFIG`.
- I2C operations are encoded in `SwI2cRequestExternal_t` and transferred through `TABLE_I2C_COMMANDS`.
- Error-reporting paths read `TABLE_ECCINFO`; AVFS diagnostics flow through `TABLE_AVFS_PSM_DEBUG`.

## Dependencies
- Depends on fixed-width integer types and the surrounding AMDGPU SMU transport layer.
- Depends on Aldebaran PMFW matching all enum assignments, array sizes, and table IDs.
- Assumes accelerator-specific higher-level code interprets XGMI, HBM-related throttling, ECC, and telemetry fields correctly.

## Integration Points
- Used by the AMDGPU Aldebaran SMU code to exchange firmware tables for datacenter GPU power management.
- Integrates with board-management devices over software I2C and with memory reliability paths through ECC information tables.
- Connects PMFW telemetry to driver-exposed sensors and throttling diagnostics.
- The XGMI and HBM-oriented constants make this interface distinct from display/APU-oriented SMU13 headers.

## Risks
- Aldebaran has a different feature and table layout from consumer SMU13 ASICs; cross-using constants from `v13_0_0`, `v13_0_7`, or APU headers would corrupt table interpretation.
- ECC table versions require careful caller selection so CE/UE fields are decoded using the firmware-supported layout.
- Table transfer status can be pending; callers that assume immediate success may race firmware table production.
- The I2C request table has a hard `MAX_SW_I2C_COMMANDS` limit and command-bit ABI that must be preserved exactly.

## Test/Build Signals
- Build success confirms Aldebaran-specific SMU code can size and name all table structures.
- Runtime signals include successful PPTABLE, metrics, I2C, AVFS debug, and ECC table transfers; sane XGMI/UCLK/FCLK levels; and correct throttler bit decoding.
- Reliability validation should include ECC table reads and error injection/reporting paths where available.
