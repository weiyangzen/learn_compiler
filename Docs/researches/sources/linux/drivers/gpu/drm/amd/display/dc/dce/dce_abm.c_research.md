# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.c

## Purpose
This file implements the DCE Adaptive Backlight Management (`abm`) object. It initializes ABM hardware registers, communicates ABM and backlight commands to DMCU through master communication registers, reads current/target backlight levels, and constructs/destroys the concrete `struct dce_abm` object.

## Important APIs and Data Structures
- `dce_abm_create()` allocates a `struct dce_abm`, constructs its base `struct abm`, and returns it through the generic ABM interface.
- `dce_abm_destroy()` frees the object and nulls the caller's pointer.
- `dce_funcs` implements `struct abm_funcs` with init, ABM level, pipe, PWM backlight, current/target backlight, and immediate-disable hooks.
- `dce_abm_set_pipe()` sends `MCP_ABM_PIPE_SET` to DMCU.
- `dmcu_set_backlight_level()` sends `MCP_BL_SET`, updates `BL1_PWM_USER_LEVEL`, writes ramp timing, and mirrors an 8-bit level into `BIOS_SCRATCH_2`.
- `dce_abm_init()` programs ABM sample rates, histogram controls, IPS coefficient selection, initial current/target/user backlight values, min/max thresholds, and read-missed-frame clears.

## Control Flow
Most mutating functions first check `abm->dmcu_is_running`; if DMCU is not running they return success without sending commands. DMCU command paths wait for `MASTER_COMM_INTERRUPT` to clear, write command parameters and command bytes, set `MASTER_COMM_INTERRUPT`, and in some cases wait again for completion. Backlight PWM programming converts unsigned 16.16 hardware level to an 8-bit scratch value, sets the pipe, writes PWM user level and ramp, triggers the DMCU command, updates BIOS scratch, and waits for DMCU readiness.

## Dependencies
The file includes Linux allocation support, `dce_abm.h`, `dm_services.h`, `reg_helper.h`, `fixed31_32.h`, `dc.h`, and `atom.h`. It depends on `struct abm`, `struct dce_abm_registers`, shift/mask tables, `REG_*` macros, `ATOM_S2_CURRENT_BL_LEVEL_*` masks, DMCU firmware protocol command IDs, and `kzalloc_obj`/`kfree`.

## Integration Points
The generic display backlight/ABM layer calls through `struct abm_funcs`. Build integration comes from `dce_abm.o` in the DCE Makefile. Resource code supplies register, shift, and mask tables from `dce_abm.h` macros. BIOS scratch updates integrate with firmware/BIOS-visible current backlight state.

## Risks
The DMCU wait timeout is fixed at 80,000 iterations with one-microsecond polling; stuck firmware can delay display operations. Functions return true even when DMCU is not running, so callers must interpret success as "no command needed" rather than confirmed hardware change. Backlight conversion assumes unsigned 17-bit 1.16 format and saturates only when bit `0x10000` is set. `controller_id == 0` forces `frame_ramp = 0`, which may surprise callers expecting ramping on controller 0.

## Test and Build Signals
Build signals include successful compilation with the ABM register tables and inclusion through `dce_abm.o`. Runtime signals include ABM init register writes, successful DMCU command handshakes, correct current/target backlight readback, BIOS scratch current-level updates, and immediate-disable behavior when panel ABM must be shut off.
