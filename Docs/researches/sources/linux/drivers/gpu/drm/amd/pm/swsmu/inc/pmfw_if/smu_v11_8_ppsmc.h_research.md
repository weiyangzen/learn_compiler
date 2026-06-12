# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v11_8_ppsmc.h

## Purpose
- Defines PPSMC response codes and mailbox message IDs for SMU 11.8 firmware.
- Covers table address setup/transfer, core/GFX clock requests and queries, DF pstate queries, S3 power-off register programming, active WGP control, telemetry reporting, GC soft reset, CAC weight operations, VMID setup, forced GFX frequency/VID, and feature queries.

## Important APIs/Data Structures
- `PPSMC_Result_*` defines the response code ABI.
- `PPSMC_MSG_*` macros are the command IDs, ending at `PPSMC_Message_Count`.
- The command set is intentionally sparse, preserving reserved IDs and firmware numbering.

## Control Flow
- Driver code sends one command at a time through the SMU mailbox and interprets response values.
- Table transfer requires driver table address high/low setup before transfer messages.
- Telemetry reporting can be started, stopped, and cleared through dedicated messages.
- Forced frequency/VID flow uses force and unforce pairs to temporarily override normal firmware policy.

## Dependencies
- Depends on SMU 11.8 firmware using the same numeric message IDs and response codes.
- Depends on companion PMFW/status definitions for interpreting feature and telemetry state.
- No include dependencies are declared in this header.

## Integration Points
- Used by AMDGPU SMU 11.8 command dispatch code.
- Integrates with clock management, telemetry collection, active WGP management, and graphics reset/debug paths.
- `SetDriverTableVMID` ties table access to GPU virtual memory setup.

## Risks
- Sparse message IDs make dense command-table assumptions unsafe.
- Force/unforce commands need balanced use to avoid leaving firmware policy overridden.
- Table VMID and address setup mistakes can break table transfers even when mailbox commands succeed.

## Test/Build Signals
- Build success validates symbol availability.
- Runtime validation includes `TestMessage`, version checks, table transfers, core/GFX clock request/query, telemetry start/stop, active WGP query, and forced-frequency cleanup.
- Error-path tests should confirm busy and prerequisite rejections are retried or surfaced correctly.
