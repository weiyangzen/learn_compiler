# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.c

## Purpose
This file implements DCN314 mailbox communication with PMFW/SMU for display clock control, DPM and watermark table transfers, z-state control, display idle optimization, and DTBCLK control.

## Important APIs/Data Structures
- `dcn314_smu_wait_for_response()` polls `MP1_SMN_C2PMSG_91` until PMFW leaves the busy state.
- `dcn314_smu_send_msg_with_param()` serializes a message by clearing the response register, writing the parameter to `MP1_SMN_C2PMSG_83`, writing the message ID to `MP1_SMN_C2PMSG_67`, and returning the output parameter.
- Public wrappers include `dcn314_smu_set_dispclk()`, `dcn314_smu_set_dppclk()`, `dcn314_smu_set_hard_min_dcfclk()`, `dcn314_smu_set_min_deep_sleep_dcfclk()`, `dcn314_smu_transfer_*()`, `dcn314_smu_set_zstate_support()`, and `dcn314_smu_set_dtbclk()`.
- `VBIOSSMC_MSG_*` constants define the DCN314 PMFW command IDs.

## Control Flow
Every public setter checks SMU presence, and p-state-sensitive calls also check `debug.pstate_enabled`. Clock requests convert kHz to ceil MHz before sending and return the SMU result converted back to kHz. Table transfers first rely on the clock manager to set high/low DRAM address registers, then send transfer commands with the table selector. Z-state support maps DCN z-state modes to bitmasks accepted by `VBIOSSMC_MSG_AllowZstatesEntry`.

## Dependencies
The file depends on `clk_mgr_internal.h` for context and SMU presence state, `reg_helper.h` for register I/O, `dm_helpers.h` for timeout reporting, DC logging, DCN314 SMU data definitions, and MP 13.0.5 register offsets.

## Integration Points
`dcn314_clk_mgr.c` calls these wrappers during construction, clock updates, watermark notification, and DPM-table import. Timeout and failure paths feed the common DC SMU timeout helper and DC logging infrastructure. Message IDs and table IDs must match the PMFW contract declared in `dcn314_smu.h` and firmware.

## Risks
The wait loop can spin for a long time before timeout, and most failures return `-1` or assert rather than providing detailed recovery. Some failed transfer and DCFCLK commands are treated specially, while other failed messages assert. The z-state disallow case sends the allow-entry message with a zero bitmask rather than the separately named disallow message, so firmware interpretation is critical.

## Test/Build Signals
Compilation validates the MP register and message constants. Runtime signals include successful nonzero SMU version, absence of timeout reports from `dm_helpers_smu_timeout()`, expected SMU log output, and correct display behavior when clock, watermark, DTBCLK, and z-state messages are issued.
