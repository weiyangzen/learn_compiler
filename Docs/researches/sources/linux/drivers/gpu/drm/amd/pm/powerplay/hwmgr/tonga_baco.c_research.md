# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/tonga_baco.c

## Purpose

This file implements Tonga-family BACO state transitions through static register-command tables. It sequences GPIO isolation, framebuffer request rejection, clock bypass, PLL shutdown, BACO entry, BACO exit, and cleanup for Tonga and an Iceland/Topaz variant path.

## Important APIs/Data Structures

- The main public API is `tonga_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)`.
- Static `struct baco_cmd_entry` arrays encode hardware command sequences: `gpio_tbl`, `enable_fb_req_rej_tbl`, `use_bclk_tbl`, `turn_off_plls_tbl`, `enter_baco_tbl`, `exit_baco_tbl`, `clean_baco_tbl`, and Topaz/Iceland-specific GPIO, exit, and cleanup tables.
- Command types include `CMD_WRITE`, `CMD_READMODIFYWRITE`, `CMD_WAITFOR`, and `CMD_DELAY_MS`, interpreted by common BACO execution code.
- `BACO_CNTL__PWRGOOD_MASK` combines GPIO, MEM, and DVO power-good bits for exit sequencing.

## Control Flow

- `tonga_baco_set_state` first calls `smu7_baco_get_state` and returns zero if the GPU is already in the requested state.
- To enter BACO, it programs GPIO isolation using the Topaz-specific table when `hwmgr->chip_id == CHIP_TOPAZ`, otherwise the full Tonga table. It then enables framebuffer request rejection, switches clocks to BCLK, turns off PLLs, and runs the BACO entry table.
- The entry sequence manipulates `mmBACO_CNTL` fields for BACO enable, BIF SCLK switch, BCLK off, isolation, analog isolation, power off, and waits for `BACO_MODE`.
- To exit BACO, it first sleeps 20 ms to satisfy regulator timing. It then runs the Topaz or Tonga exit table, followed by the corresponding cleanup table if the exit command sequence reports success.
- The function returns `0` for no-op or successful command paths reached through the nested success checks, and `-EINVAL` for unsupported requested states or fallthrough after a transition path.

## Dependencies

- The file depends on `amdgpu.h`, `tonga_baco.h`, and generated register headers for GMC 8.1, BIF 5.0, DCE 10.0, and SMU 7.1.2.
- It calls `smu7_baco_get_state` and `baco_program_registers`, which are defined outside this file in the SMU7/common BACO support.
- Timing uses `msleep(20)` during BACO exit.
- Register constants and bit masks come from the included generated headers.

## Integration Points

- The SMU7/Tonga BACO manager calls `tonga_baco_set_state` to perform actual hardware enter/exit sequences after support checks.
- `baco_program_registers` is the command-table interpreter, so this file supplies data-driven sequences rather than open-coded MMIO operations.
- The function integrates with chip selection through `hwmgr->chip_id`, using a reduced Iceland/Topaz GPIO and cleanup flow.
- BIOS scratch registers are cleared in cleanup tables, integrating BACO transitions with firmware-visible scratch state.

## Risks

- The final return behavior is subtle: the function returns zero from inside nested success paths, but falls through to `-EINVAL` otherwise. The surrounding `if (baco_program_registers(...))` pattern depends on the helper's return convention.
- Command tables directly manipulate clocks, PLLs, memory controller IO, GPIO, and BACO control bits. Any table ordering error can prevent entry, prevent exit, or leave hardware partially isolated.
- Topaz/Iceland has separate shorter tables. Accidentally using Tonga tables on Topaz, or vice versa, risks board-specific breakage.
- The 20 ms exit delay is a hardware timing requirement. Removing or shortening it can violate regulator off/on timing.
- There is no null check for `hwmgr`; callers must only invoke this with a valid hardware manager and accessible registers.

## Test/Build Signals

- Build signal: all referenced register names, masks, shifts, `struct baco_cmd_entry`, command enum values, and BACO state definitions must resolve.
- Entry signal: after requesting `BACO_STATE_IN`, `smu7_baco_get_state` should report in-state and the `BACO_MODE` wait in `enter_baco_tbl` should complete.
- Exit signal: after requesting `BACO_STATE_OUT`, power-good waits, RCU BIF config completion, and final `BACO_MODE == 0` wait should complete.
- Variant signal: `CHIP_TOPAZ` should use the Iceland-specific GPIO, exit, and cleanup tables; other chips should use the full Tonga sequences.
