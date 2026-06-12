# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_panel_cntl.c

## Purpose
`dce_panel_cntl.c` implements DCE panel power/backlight control. It initializes and restores PWM state, reads the current backlight as a 16-bit value, checks panel power and backlight state, stores backlight registers, sets backlight duty cycle, and exposes these operations through `struct panel_cntl_funcs`.

## Important APIs/Data Structures
- `TO_DCE_PANEL_CNTL()` converts generic `struct panel_cntl *` to private `struct dce_panel_cntl *`.
- `dce_get_16_bit_backlight_from_pwm()` reads PWM period/bit count and duty cycle fields and converts them into a normalized 16-bit backlight level.
- `dce_panel_cntl_hw_init()` restores cached PWM registers when available, otherwise caches BIOS-initialized values or writes fallback defaults, claims backlight control via `BIOS_SCRATCH_2`, enables PWM, unlocks the register group, and returns current brightness.
- `dce_is_panel_backlight_on()` and `dce_is_panel_powered_on()` inspect power-sequence and override fields.
- `dce_store_backlight_level()` caches PWM and reference-divider registers.
- `dce_driver_set_backlight()` converts a U16.16 requested brightness to an active PWM duty cycle and commits it under the backlight register lock.
- `dce_panel_cntl_construct()` initializes the base object, stored backlight cache, register tables, and callback table.

## Control Flow
Construction binds the panel controller instance to DCE register, shift, and mask tables and installs `dce_link_panel_cntl_funcs`. Hardware init is expected to run before normal brightness updates; it restores or discovers PWM period/duty settings, sets the BIOS scratch bit indicating driver brightness control, enables PWM output, unlocks the group lock, and reports the current brightness. Later brightness updates lock the group, program duty cycle, unlock, and wait for update completion.

## Dependencies
- Includes `reg_helper.h`, `core_types.h`, `dc_dmub_srv.h`, `panel_cntl.h`, `dce_panel_cntl.h`, and `atom.h`.
- Uses `ATOM_S2_VRI_BRIGHT_ENABLE` from AtomBIOS definitions.
- Depends on `div_u64`, `kfree`, and register helper macros.
- Uses the stored backlight register cache embedded in the generic `struct panel_cntl`.

## Integration Points
- Backlight management code calls this through the generic `panel_cntl` function table.
- BIOS/VBIOS boot initialization is assumed to have provided usable PWM values; this code caches or restores them.
- Power sequence state is read from LVTMA registers, while driver ownership is recorded through `BIOS_SCRATCH_2`.
- The register table can be provided by either DCE or DCN-style macros from the companion header.

## Risks
- PWM conversion uses bit shifts based on `BL_PWM_PERIOD_BITCNT`; invalid bit counts could overflow or underflow shift operations.
- Fallback hard-coded PWM defaults are used if BIOS values are absent or suspicious, which may be wrong for some panels.
- `dce_panel_cntl_hw_init()` always sets the BIOS scratch brightness-enable bit; coordination with firmware or other backlight owners must be correct.
- `dce_driver_set_backlight()` assumes a nonzero masked PWM period and valid bit count; bad register values can produce incorrect brightness.
- There is no explicit DMUB interaction in this implementation despite including `dc_dmub_srv.h`.

## Test/Build Signals
- Build signals include successful expansion of all panel register and field macros from `dce_panel_cntl.h`.
- Runtime signals include correct restored brightness after resume/init, correct PWM enable state, panel power/backlight state reads, and `REG_WAIT` clearing `BL_PWM_GRP1_REG_UPDATE_PENDING` after brightness updates.
- Brightness tests should cover fractional PWM enabled and disabled cases.
