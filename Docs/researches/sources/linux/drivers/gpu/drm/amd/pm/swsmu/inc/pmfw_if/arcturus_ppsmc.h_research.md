# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/arcturus_ppsmc.h

## Purpose

`arcturus_ppsmc.h` defines the Arcturus PMFW/SMC mailbox message and response-code ABI. It gives the Arcturus backend stable numeric constants for feature control, DPM, table transfer, BACO, power gating, reset, debug, WAFL/XGMI, OOB, serial number, and light SBR operations.

## Important APIs and Data Structures

- Response code macros match the common SMC response vocabulary: OK, failed, unknown command, rejected prerequisite, and rejected busy.
- `PPSMC_MSG_*` constants are grouped by function: basic/version/feature/table setup, BACO/BAMACO/BOMACO, DPM frequency controls, workload and DF switch controls, power limits, VCN power gating, reset/shutdown, BTC, debug DRAM log, WAFL/XGMI, memory channel enablement, bad HBM page count, DFC/GMI powerdown control, serial number reads, and light SBR.
- `PPSMC_Message_Count` indicates the core message range; the serial number and light SBR messages are defined beyond that contiguous count.
- `PPSMC_Result` and `PPSMC_Msg` are `uint32_t` typedefs.

## Control Flow

The header has no executable control flow. Its constants are consumed by backend message maps. Common code issues logical operations such as `smu_write_pptable`, `smu_system_features_control`, `smu_dpm_set_vcn_enable`, or `smu_set_xgmi_pstate`; the Arcturus backend chooses the relevant `PPSMC_MSG_*` ID from this header and sends it to PMFW.

The light SBR message has a documented argument convention where `1` enables light secondary bus reset handling and `0` disables it. Other messages rely on backend-specific argument formatting.

## Dependencies

The header depends on fixed-width integer types and is wrapped in `#pragma pack(push, 1)`, though it only defines macros and scalar typedefs. It is part of the PMFW interface set and is not meant to depend on AMDGPU core types.

## Integration Points

`amdgpu_smu.c` selects the Arcturus backend for MP1 IP version `11.0.2`. That backend uses this header with the common `amdgpu_smu.h` mapping helpers to translate generic `enum smu_message_type` values into Arcturus PMFW command IDs. Related firmware table shapes live in `smu11_driver_if_arcturus.h`.

## Risks

Arcturus message IDs differ from Aldebaran and Navi-era IDs, so constants must never be shared across ASIC backends by assumption. Messages beyond `PPSMC_Message_Count` can be easy to omit from validation or map bounds if code assumes a contiguous range. Reset, BACO, and VCN power-gating messages affect device state directly and require correct preconditions in the backend and common lifecycle code.

## Test and Build Signals

Compile signals include successful Arcturus backend maps and no missing message constants. Runtime signals include valid `GetSmuVersion` and `GetDriverIfVersion` responses, successful PP table transfer, feature mask operations, BACO entry/exit when supported, VCN power-up/down, XGMI operations, serial number reads, and firmware responses that are not `UnknownCmd`.
