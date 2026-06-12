# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v13_0_12_ppsmc.h

## Purpose
- Defines the PPSMC command and response namespace for SMU 13.0.12 firmware.
- Supports server/datacenter management operations including PMFW versioning, feature control, table transfers, driver table addressing, power limits, throttler masks, metrics, RAS/MCA, partitions, PCIe, xGMI, and reset-related commands.

## Important APIs/Data Structures
- `PPSMC_Result_*` defines common response codes.
- `PPSMC_MSG_*` macros are the mailbox command IDs.
- `PPS_PMFW_IF_VER` records the major/minor interface string when present in this generation.
- Any trailing enums define argument values for specific command families.

## Control Flow
- Driver code sends mailbox commands and checks for OK, busy, unknown, or prerequisite-failed responses.
- Metrics/static/VF table reads use driver table address setup and table-transfer messages.
- Management commands set or query platform policy, RAS state, partition state, and link behavior through numeric message arguments.

## Dependencies
- Depends on SMU 13.0.12 firmware command decoding and the table layouts in `smu_v13_0_12_pmfw.h`.
- Requires correct mailbox serialization in the caller because PMFW can return busy.
- Does not itself define table payloads.

## Integration Points
- Used by AMDGPU SMU 13.0.12 code for telemetry, management, RAS, partitioning, and platform policy.
- Integrates with datacenter monitoring through table-transfer commands that retrieve metrics/static data.
- RAS commands integrate with MCA/error handling and service workflows.

## Risks
- The command surface is broader than client APU/GPU variants; accidentally sharing command maps across variants can send unsupported IDs.
- Management and RAS commands may have destructive or persistent effects depending on firmware behavior.
- Busy response handling is important during concurrent telemetry, reset, or partition operations.

## Test/Build Signals
- Compile success confirms command definitions are available.
- Runtime validation should include test/version commands, table transfers for metrics/static/VF data, feature queries, power-limit commands, RAS/MCA commands, and reset commands.
- Unknown-command responses on older firmware should be surfaced as interface mismatch rather than ignored.
