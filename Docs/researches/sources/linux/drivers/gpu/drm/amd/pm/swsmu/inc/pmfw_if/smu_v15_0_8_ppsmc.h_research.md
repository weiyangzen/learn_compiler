# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/smu_v15_0_8_ppsmc.h

## Purpose
This header defines the PPSMC command ABI for SMU 15.0.8. It maps driver-visible PM messages to numeric firmware command IDs, response codes, reset type arguments, and PLPD mode arguments.

## Important APIs/Data Structures
- Response codes: `PPSMC_Result_OK`, `PPSMC_Result_Failed`, `PPSMC_Result_UnknownCmd`, `PPSMC_Result_CmdRejectedPrereq`, and `PPSMC_Result_CmdRejectedBusy`.
- Message IDs: `PPSMC_MSG_TestMessage` through `PPSMC_MSG_SetSoftMaxFclk`, plus `PPSMC_Message_Count`.
- Reset arguments: `PPSMC_RESET_TYPE_DRIVER_MODE_1_RESET`, `_MODE_2_RESET`, and `_MODE_3_RESET`.
- PLPD arguments: `PPSMC_PLPD_MODE_DEFAULT` and `PPSMC_PLPD_MODE_OPTIMIZED`.
- Typedefs: `PPSMC_Result` and `PPSMC_MSG` as `uint32_t` firmware ABI values.

## Control Flow
The file does not execute code. It defines the numeric command vocabulary used by the SMU message layer when it sends commands through the SMC mailbox and interprets returned status words.

## Dependencies
- Requires `uint32_t` from the including translation unit.
- Couples tightly to the SMU common message mapping tables and firmware mailbox transport.
- Version-specific to PMFW/PPSMC for SMU 15.0.8.

## Integration Points
- Used by SMU 15.0.8 message maps to translate `enum smu_message_type` entries to firmware command IDs.
- Complements `smu_v15_0_8_pmfw.h`, whose metrics and static table payloads are fetched by several commands defined here.
- RAS and bad-page query commands connect this power-management interface to reliability/error-handling paths.

## Risks
- Numeric command ID drift is a firmware ABI break; the common message names are only safe if mapped to the correct `PPSMC_MSG_*` value.
- Comments indicate multi-argument commands such as DRAM address setup; callers must provide arguments in the firmware-expected order.
- `PPSMC_Message_Count` must remain consistent with the highest command ID to avoid incomplete mapping tables.

## Test/Build Signals
- Header-only constants are validated indirectly by board-specific SMU code compiling and by runtime command success/failure responses.
- Rejected/busy response codes are diagnostic signals for mailbox sequencing and prerequisite checks.
