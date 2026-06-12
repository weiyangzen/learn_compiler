# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu9_smumgr.h

## Purpose

This header declares the common SMU9 mailbox helper API used by SOC15/Vega-era PowerPlay SMU managers. It provides prototypes for SMC running-state detection, command sending, parameterized command sending, and argument readback.

## Important APIs/Data Structures

- `smu9_is_smc_ram_running(struct pp_hwmgr *hwmgr)`: checks MP1 firmware running state.
- `smu9_send_msg_to_smc(struct pp_hwmgr *hwmgr, uint16_t msg)`: sends a command without an explicit parameter.
- `smu9_send_msg_to_smc_with_parameter(struct pp_hwmgr *hwmgr, uint16_t msg, uint32_t parameter)`: sends a command with an argument.
- `smu9_get_argument(struct pp_hwmgr *hwmgr)`: reads the firmware argument/return register.

No private structures are declared here; state comes from `struct pp_hwmgr` and the active ASIC backend.

## Control Flow

The header has no control flow. Implementations in `smu9_smumgr.c` choose PF or one-VF mailbox registers at runtime using `hwmgr->pp_one_vf`, wait for responses, write commands and parameters, and read back arguments.

## Dependencies

The prototypes depend on `struct pp_hwmgr`, `uint16_t`, `uint32_t`, and `bool` being visible through the including compilation unit. The implementation depends on Vega10/SOC15 MP1 register definitions and PowerPlay wait helpers.

## Integration Points

ASIC-specific SMU9 managers can include this header and assign these helpers into their `pp_smumgr_func` tables. Generic callers then reach them through `smum_send_msg_to_smc()` and `smum_send_msg_to_smc_with_parameter()` in `smumgr.c`, gaining the shared locking and optional response readback behavior.

## Risks

- The header exposes raw mailbox operations. Callers must understand that the implementation logs some firmware failures but may still return success.
- There is no table-management or initialization API here; it must be combined with ASIC-specific SMU9 code.
- Missing required type declarations before including this header will cause compile failures because it does not include common integer or hwmgr headers itself.

## Test/Build Signals

Build validation comes from SMU9 ASIC files including this header and linking against `smu9_smumgr.c`. Runtime validation is successful message transport and argument readback through generic `smumgr` wrappers.
