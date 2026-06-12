# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu9_smumgr.c

## Purpose

This file implements common SMU9 mailbox helpers for Vega10/SOC15-era PowerPlay support. It checks whether MP1 firmware is running, sends SMC messages with or without parameters, waits for firmware responses, and reads the returned argument register. It is a lower-level helper module rather than a complete `pp_smumgr_func` table in this file.

## Important APIs/Data Structures

- `smu9_is_smc_ram_running()`: reads MP1 firmware flags via the PCIe aperture and returns true when interrupts are enabled.
- `smu9_send_msg_to_smc()`: sends a message and waits for firmware response.
- `smu9_send_msg_to_smc_with_parameter()`: writes an argument, sends a message, and waits for response.
- `smu9_get_argument()`: reads the response argument register.
- `smu9_wait_for_response()`: private helper that waits for mailbox response content to become nonzero.
- `smu9_send_msg_to_smc_without_waiting()`: private helper that writes the command mailbox.

The file uses two mailbox layouts: normal PF mode uses C2PMSG_66/82/90, while `hwmgr->pp_one_vf` mode uses C2PMSG_101/102/103.

## Control Flow

`smu9_is_smc_ram_running()` reads `smnMP1_FIRMWARE_FLAGS` through `RREG32_PCIE()` and tests `MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED_MASK`.

For normal message send, `smu9_send_msg_to_smc()` first waits for any previous response. It clears the response register appropriate to PF or one-VF mode, writes the message through `smu9_send_msg_to_smc_without_waiting()`, waits again, and logs an error if the response value is not `1`. The parameter variant is identical except it writes the parameter register before dispatch.

`smu9_wait_for_response()` selects the correct response register based on `pp_one_vf`, calls `phm_wait_for_register_unequal()` with the matching content mask, logs `No response from smu` on timeout, and returns the final response register value.

`smu9_get_argument()` mirrors the PF/VF split and reads either C2PMSG_82 or C2PMSG_102.

## Dependencies

The file depends on `smumgr.h` for `struct pp_hwmgr`, `smu9_smumgr.h` for prototypes, Vega10/SOC15 register definitions, SOC15 register access macros, `phm_wait_for_register_unequal()`, and PowerPlay debug/logging support.

It uses MP1 public aperture constants and mailbox register definitions from the SOC15/Vega include stack.

## Integration Points

SMU9 ASIC-specific managers can use these functions in their callback tables for `send_msg_to_smc`, `send_msg_to_smc_with_parameter`, and `get_argument`, while generic code calls them through `smumgr.c` wrappers. The `pp_one_vf` conditional integrates single-VF virtualization mailbox routing into the same API surface.

## Risks

- Send functions log firmware errors but return 0 even when the response is not success, weakening error propagation.
- PF and one-VF mailbox register choices must remain synchronized with firmware expectations.
- `smu9_is_smc_ram_running()` relies only on the interrupts-enabled firmware flag; it does not validate full firmware readiness.
- Timeout logging comes from the wait helper, but the returned response may still be consumed as if the message completed.

## Test/Build Signals

Build signals include successful compilation with Vega10/SOC15 MP1 register definitions. Runtime signals include true SMC-running detection after firmware boot, mailbox response value `1` for supported messages, correct argument readback, and valid operation in both PF and `pp_one_vf` paths.
