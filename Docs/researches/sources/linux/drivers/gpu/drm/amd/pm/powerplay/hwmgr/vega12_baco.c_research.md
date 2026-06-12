# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_baco.c

## Purpose

`vega12_baco.c` implements the Vega12 BACO state transition sequence. BACO is controlled by ordered command tables that program NBIF and THM registers, wait for mode bits, delay where required, optionally ask SMC firmware to enter BACO, and clean BIOS scratch registers after exit.

## Important APIs and Data Structures

The only exported function is `vega12_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)`.

The core data is four static `struct soc15_baco_cmd_entry` arrays: `pre_baco_tbl`, `enter_baco_tbl`, `exit_baco_tbl`, and `clean_baco_tbl`. They encode command type, hardware IP, instance, register base index, register offset, field mask, field shift, delay/wait parameters, and values.

`pre_baco_tbl` disables doorbell monitoring/framebuffer enable behavior and sets BACO bypass/reset interrupt mask bits. `enter_baco_tbl` waits for SOC domain idle, enables BACO bits, applies THM isolation/refclk/reset/power-off sequencing, delays, and waits for BACO mode. `exit_baco_tbl` reverses power-off/isolation/clock/reset/enable bits and waits for BACO exit. `clean_baco_tbl` clears BIOS scratch registers 6 and 7.

## Control Flow

`vega12_baco_set_state()` first reads the current state with `smu9_baco_get_state()`. If the ASIC is already in the requested state, it returns success.

For `BACO_STATE_IN`, it programs `pre_baco_tbl`. If that table succeeds, it sends `PPSMC_MSG_EnterBaco` to SMC. If the SMC message succeeds, it programs `enter_baco_tbl`; success returns `0`, and any failure falls through to `-EINVAL`.

For `BACO_STATE_OUT`, it sleeps for 20 ms to satisfy the hardware off/on regulator interval, programs `exit_baco_tbl`, then programs `clean_baco_tbl`; success returns `0`, and failure falls through to `-EINVAL`.

Any state other than IN or OUT returns `-EINVAL`.

## Dependencies

The file includes `amdgpu.h`, `soc15.h`, `soc15_hw_ip.h`, `vega10_ip_offset.h`, `soc15_common.h`, `vega12_inc.h`, `vega12_ppsmc.h`, and `vega12_baco.h`.

It depends on SOC15 BACO command execution via `soc15_baco_program_registers()`, state query via `smu9_baco_get_state()`, SMC message delivery through `smum_send_msg_to_smc_with_parameter()`, register and field macros for NBIF/THM/BACO blocks, `ARRAY_SIZE()`, and `msleep()`.

## Integration Points

The function is declared in `vega12_baco.h` for callers in the Vega12 PowerPlay/hwmgr stack. It integrates with the shared SMU9 BACO model through `enum BACO_STATE` and `smu9_baco_get_state()`.

Hardware integration is entirely table-driven through SOC15 command entries. Firmware integration is limited to the `PPSMC_MSG_EnterBaco` message during entry.

## Risks

The success logic relies on `soc15_baco_program_registers()` returning a truthy value on success. That is non-obvious from the local code and should be checked before changing the condition style.

BACO entry and exit are highly order-sensitive. Reordering table entries, changing delays, or altering wait masks can leave the device partially isolated, powered off, or stuck in BACO mode.

The current-state query return value is not checked. If `smu9_baco_get_state()` fails but leaves `cur_state` undefined or stale, the function may make an incorrect transition decision.

Exit always sleeps 20 ms before programming registers. Removing or shortening this delay would violate the explicit hardware timing comment.

## Test and Build Signals

Build signals include availability of SOC15 BACO command types, register macros, `enum BACO_STATE`, `PPSMC_MSG_EnterBaco`, and the prototype in `vega12_baco.h`.

Runtime validation should cover no-op transitions, IN transition through pre-table, SMC message, and enter-table, OUT transition through delay, exit-table, and clean-table, and failure paths for command-table execution or SMC message rejection. Register traces should show BACO mode wait conditions reaching expected values.
