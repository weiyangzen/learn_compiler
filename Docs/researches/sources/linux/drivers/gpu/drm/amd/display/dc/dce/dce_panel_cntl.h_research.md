# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_panel_cntl.h

## Purpose
`dce_panel_cntl.h` defines the DCE/DCN-compatible panel controller register contract for power sequencing and PWM backlight control. It provides register-list macros, shift/mask field lists, a DCE-specific panel controller wrapper, and the constructor declaration used by `dce_panel_cntl.c`.

## Important APIs/Data Structures
- `DCE_PANEL_CNTL_REG_LIST()` enumerates LVTMA power-sequence registers, backlight PWM registers, group lock, and `BIOS_SCRATCH_2`.
- `DCN_PANEL_CNTL_REG_LIST()` provides a base-indexed variant for DCN-style address generation while keeping the same struct shape.
- `DCE_PANEL_CNTL_MASK_SH_LIST()` lists fields for backlight on/digital on overrides, power target state, PWM reference divider, PWM period/bit count, active duty cycle, fractional enable, PWM enable, and group-lock update state.
- `struct dce_panel_cntl_registers` stores register offsets for power sequencing, PWM control, lock, reference divider, and BIOS scratch.
- `struct dce_panel_cntl_shift` and `struct dce_panel_cntl_mask` store field metadata.
- `struct dce_panel_cntl` embeds `struct panel_cntl` and attaches DCE register/field tables.
- `dce_panel_cntl_construct()` initializes the wrapper.

## Control Flow
This header does not execute control flow. It supplies the static register and bitfield metadata needed by the C implementation. Resource code chooses DCE or DCN register-list macros, constructs a `struct dce_panel_cntl`, and the implementation uses the embedded generic panel controller function table for runtime operations.

## Dependencies
- Includes `panel_cntl.h`.
- Requires register address macros such as `mmLVTMA_*`, `SR`, `NBIO_SR`, and `BASE()` from generated AMD display headers.
- Shift/mask macros depend on generated field names for LVTMA power-sequence and BL PWM registers.

## Integration Points
- `dce_panel_cntl.c` uses this wrapper to implement generic panel controller callbacks.
- DCE and DCN resource code can share the same struct and constructor with different register address macro expansion.
- Backlight restore and power-state queries depend on the field names enumerated here.

## Risks
- DCE and DCN address macros differ; using the wrong list for a generation would point panel control at incorrect registers.
- The register struct assumes a single power-sequence instance through LVTMA naming, while the implementation sets `pwrseq_inst = 0`; multi-instance assumptions must be handled outside this header.
- PWM field widths and masks must match hardware exactly because brightness conversion relies on `BL_PWM_PERIOD_BITCNT` and `BL_ACTIVE_INT_FRAC_CNT`.

## Test/Build Signals
- Static table initialization for DCE and DCN register lists is the primary build signal.
- Runtime coverage comes from panel power-on state checks, backlight reads, brightness writes, suspend/resume restore, and BIOS scratch ownership behavior.
