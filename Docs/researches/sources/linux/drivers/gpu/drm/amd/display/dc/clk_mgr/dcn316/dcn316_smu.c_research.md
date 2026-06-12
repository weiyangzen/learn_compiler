# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_smu.c

## Purpose
This file implements DCN316 SMU mailbox wrappers for PMFW version detection, display/DPP/DCF clock requests, idle optimization, DPM and watermark table transfer, PME workaround, DTBCLK control, DPREFCLK query, and FCLK query.

## Important APIs/Data Structures
- `dcn316_smu_wait_for_response()` polls `MP1_SMN_C2PMSG_91` until PMFW response is not busy.
- `dcn316_smu_send_msg_with_param()` writes the parameter to `MP1_SMN_C2PMSG_83`, writes the command to `MP1_SMN_C2PMSG_67`, waits for completion, and returns the output parameter.
- Public wrappers include `dcn316_smu_set_dispclk()`, `dcn316_smu_set_hard_min_dcfclk()`, `dcn316_smu_set_min_deep_sleep_dcfclk()`, `dcn316_smu_set_dppclk()`, `dcn316_smu_transfer_*()`, `dcn316_smu_set_dtbclk()`, `dcn316_smu_get_dpref_clk()`, and `dcn316_smu_get_smu_fclk()`.
- `VBIOSSMC_MSG_*` constants identify the PMFW commands used by this generation.

## Control Flow
The helper waits for readiness, clears the response register, writes argument and command, waits for completion, reports timeout on busy, and returns the argument register. Public clock wrappers are mostly thin guard/convert/send/convert routines. DCFCLK and idle optimization are disabled when `debug.pstate_enabled` is false. Table transfers depend on the caller to program DRAM address high and low first.

## Dependencies
The file depends on DC core and clock-manager internals, `reg_helper.h`, `dm_helpers.h`, DCN316 SMU ABI definitions, MP 13.0.8 offsets and masks, and DC logging.

## Integration Points
`dcn316_clk_mgr.c` calls these functions in construction, watermark notification, DPM-table import, runtime clock updates, and PME workaround. The timeout path integrates with common DC SMU timeout reporting.

## Risks
Failure handling is limited: non-busy failure codes are not fully decoded, and failed messages can lead to negative or stale returned clock values. Long polling timeouts can delay clock updates. Firmware command IDs and table selectors must remain synchronized with the DCN316 PMFW ABI.

## Test/Build Signals
Build success verifies MP register definitions and API declarations. Runtime validation includes nonzero PMFW version, plausible DPREFCLK/FCLK reads, no timeout helper reports, successful DPM/watermark transfers, and correct display behavior across DTBCLK and p-state transitions.
