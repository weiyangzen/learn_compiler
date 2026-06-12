# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_6_ppsmc.h

## Purpose
- Defines the SMU 13.0.6 PPSMC response codes and message IDs.
- Covers firmware/version queries, feature controls, table transfers, power limits, RAS/MCA operations, metrics/static/VF data access, link management, resets, and other platform management commands.

## Important APIs/Data Structures
- `PPSMC_Result_*` constants define the mailbox response ABI.
- `PPSMC_MSG_*` macros define the command namespace and `PPSMC_Message_Count`.
- Commands are intended to operate with metrics/static table layouts from `smu_v13_0_6_pmfw.h`.

## Control Flow
- Driver sends mailbox commands, usually one at a time, and must handle busy/prerequisite responses.
- Table access uses address setup and transfer commands before parsing one of the versioned metrics/static/VF table structs.
- RAS and reset commands trigger firmware-side diagnostic or recovery actions.

## Dependencies
- Depends on SMU 13.0.6 firmware command-number compatibility.
- Depends on `smu_v13_0_6_pmfw.h` for table payload definitions.
- Caller-side mailbox implementation must serialize commands and preserve argument units.

## Integration Points
- Used by AMDGPU SMU 13.0.6 management, telemetry, RAS, and reset flows.
- Integrates with virtualization through VF metrics commands and with platform monitoring through static/metrics table reads.
- Link and reset commands connect firmware management to PCIe/xGMI and device recovery code.

## Risks
- Command availability may differ across firmware revisions; optional probes should treat unknown-command results carefully.
- RAS and reset commands can have disruptive side effects if invoked with wrong arguments.
- Metrics table version mismatches can make successful transfers produce invalid telemetry.

## Test/Build Signals
- Build success confirms constants compile in SMU 13.0.6 code.
- Runtime validation should include test/version messages, table transfers, metrics/static/VF reads, feature queries, RAS/MCA operations, and reset paths.
- Stress tests should cover busy responses during concurrent telemetry polling and recovery operations.
