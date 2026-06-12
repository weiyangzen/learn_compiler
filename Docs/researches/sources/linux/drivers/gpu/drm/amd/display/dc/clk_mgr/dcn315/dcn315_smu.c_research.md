# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_smu.c

## Purpose
This file implements DCN315 PMFW/SMU mailbox operations for display clocks, DCFCLK, DPPCLK, table transfers, idle optimization, PME workaround, DPREFCLK/DTBCLK queries, and DTBCLK enablement.

## Important APIs/Data Structures
- `dcn315_smu_wait_for_response()` polls `MP1_SMN_C2PMSG_38` for a non-busy response.
- `dcn315_smu_send_msg_with_param()` writes parameters to `MP1_SMN_C2PMSG_37` and sends the command through an indirect `IX_REG_SET_SYNC()` write to `mmMP1_C2PMSG_3`, retrying command writes up to `SMU_REGISTER_WRITE_RETRY_COUNT`.
- Public wrappers include `dcn315_smu_set_dispclk()`, `dcn315_smu_set_dppclk()`, `dcn315_smu_set_hard_min_dcfclk()`, `dcn315_smu_transfer_*()`, `dcn315_smu_get_dpref_clk()`, `dcn315_smu_get_dtbclk()`, and `dcn315_smu_set_dtbclk()`.
- Local `VBIOSSMC_MSG_*` constants define the DCN315 PMFW command IDs.

## Control Flow
Each wrapper checks `clk_mgr->smu_present`; DCFCLK and display-idle optimization additionally require `debug.pstate_enabled`. Clock requests use MHz parameters produced from kHz inputs. Table-transfer wrappers assume the caller has already programmed high/low DRAM addresses. The send helper waits for readiness, clears response, writes the argument, retries the command ID write with readback verification, waits again, reports timeout, and returns the response argument register.

## Dependencies
The file depends on `clk_mgr_internal.h`, `reg_helper.h`, `dm_helpers.h`, `dcn315_smu.h`, MP 13.0.5 register offsets, and DC logging. It also defines local MP0 base and BIF/RSMU register constants for indirect access.

## Integration Points
`dcn315_clk_mgr.c` uses these wrappers for construction-time SMU version/DPREFCLK/DPM queries, runtime clock changes, watermark notification, DTBCLK toggling, and PME workaround. Timeout reporting integrates with the common `dm_helpers_smu_timeout()` path.

## Risks
The indirect command write path can fail if the readback never matches; the helper logs retries but still proceeds after the retry loop. It only treats a busy response as a timeout condition and does not distinguish all PMFW failure codes. Returning `-1 * 1000` from failed clock wrappers can propagate negative actual frequencies if callers use the return value.

## Test/Build Signals
Build success verifies MP offsets, indirect register macros, and message declarations. Runtime signals include successful PMFW version, stable command write readbacks, no timeout helper calls, sensible DPREFCLK/DTBCLK readbacks, and correct DPM/watermark transfer behavior.
