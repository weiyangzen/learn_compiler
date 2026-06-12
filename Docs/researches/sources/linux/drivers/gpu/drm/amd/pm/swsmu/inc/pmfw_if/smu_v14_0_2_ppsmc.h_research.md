# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v14_0_2_ppsmc.h

## Purpose
- Defines PPSMC response and message IDs for SMU 14.0.2 firmware.
- Extends the classic feature-mask/table-transfer command set with STB/OBM trace logging, profiling mode, GFX DCS, audio stutter workaround, UMSCH, VFFLR, memory page retirement, shadow DPM, mode3 reset, direct address table transfers, SVI3 voltage, policy update, external power connector support, and UCLK overdrive preload.

## Important APIs/Data Structures
- `PPSMC_Result_*` defines response codes.
- `PPSMC_MSG_*` macros define the command namespace through `PPSMC_Message_Count`.
- Newer address-oriented commands such as `SetDriverDramAddr`, `SetToolsDramAddr`, and transfer-with-address variants coexist with older high/low address messages.

## Control Flow
- Driver sends mailbox messages and handles result codes, including busy retries.
- Table transfers can use legacy high/low address setup or newer direct-address variants depending on caller support.
- Logging and profiling flow sets buffer addresses/sizes, enables trace/profiling mode, and dumps STB/OBM data.
- Power-management flow includes GFXOFF, GFX DCS, UMSCH, audio workaround, and reset commands.

## Dependencies
- Depends on SMU 14.0.2 PMFW command numbering and supported argument encodings.
- Depends on matching driver-interface table definitions for table payloads.
- Requires callers to distinguish legacy and direct-address transfer paths.

## Integration Points
- Used by AMDGPU SMU 14.0.2 command dispatch.
- Integrates with diagnostics through STB/OBM/profiling commands.
- Integrates with RAS and recovery through VFFLR, memory page retirement, mode3 reset, and host interrupt commands.

## Risks
- Coexisting legacy and direct-address transfer messages can cause wrong addressing if code paths are mixed.
- Some commands are commented as removable, so optional command probing must handle unknown responses.
- Diagnostics commands may expose or clear firmware state; use requires careful sequencing.

## Test/Build Signals
- Build success validates message definitions.
- Runtime validation should include both table transfer styles where supported, STB/OBM logging, feature queries, GFX DCS, UMSCH, VFFLR, SVI3 voltage query, policy update, and reset paths.
- Error-path tests should verify unknown-command and busy responses on optional commands.
