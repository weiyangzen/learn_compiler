# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_0_ppsmc.h

## Purpose
- Defines the generic SMU 11.0 PPSMC mailbox command and result namespace.
- Covers feature enablement, driver/tools DRAM addresses, table transfers, PPTable selection, BACO, DPM clock limits, GFXOFF, media block power, MP1 lifecycle, PPT, AC/DC, logging, DIDT, display count, Gemini, overdrive voltage, and UMC workarounds.

## Important APIs/Data Structures
- `PPSMC_Result_*` defines the shared firmware response codes.
- `PPSMC_MSG_*` macros define command IDs from `TestMessage` through `GetUMCFWWA`, with `PPSMC_Message_Count` set to the upper bound.
- `typedef uint32_t PPSMC_Result;` and `typedef uint32_t PPSMC_Msg;` give callers integer types for mailbox results and commands.
- `PPSMC_GET_AVFS_CURVE` and `PPSMC_GET_OVERDRIVE_CURVE` define subcommands for curve retrieval.

## Control Flow
- Driver code sends these commands over the SMU mailbox and branches on `PPSMC_Result_*`.
- Table-transfer flow programs the driver or tools DRAM address, then uses the transfer command for SMU-to-DRAM or DRAM-to-SMU movement.
- Feature flow writes allowed masks, enables/disables low/high feature halves, and queries enabled features.

## Dependencies
- Depends on SMU 11.0 firmware matching the exact numeric command assignments.
- Depends on adjacent driver-interface table headers for table payload layout.
- Exposes only macro constants and `uint32_t` typedefs, so including code must already provide fixed-width integer types.

## Integration Points
- Used by AMDGPU SMU 11.0 support for clocks, features, media power, suspend/shutdown/reset, overdrive, and telemetry/logging.
- Integrates with display/audio through dummy pstate and BACO audio D3 PME messages.
- Integrates with multi-GPU and Gemini paths through aperture and fan boost messages.

## Risks
- Some IDs are non-contiguous and comments/spacing show legacy evolution; consumers should use symbolic names only.
- Low/high feature-mask split must match a 64-bit feature model; mixing halves can enable the wrong firmware feature.
- `ArmD3` is assigned far from nearby BACO messages, so dense-table assumptions are unsafe.

## Test/Build Signals
- Compile success checks availability of command definitions for SMU 11.0 paths.
- Runtime tests should cover version query, feature enable/query, PPTable transfer, GFXOFF allow/disallow, VCN/JPEG power, MP1 prepare paths, and PPT limit messages.
- Firmware rejections should be handled distinctly for unknown command, prerequisite failure, and busy retry.
