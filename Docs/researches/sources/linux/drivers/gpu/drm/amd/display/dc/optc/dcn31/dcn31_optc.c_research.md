# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn31/dcn31_optc.c

## Purpose
This file implements the DCN 3.1 OPTC timing-generator function table and the DCN31-specific register programming for CRTC enable/disable, ODM combine memory selection, DRR setup, ODM initialization, and debug state readback.

## Important APIs/Data Structures
- `dcn31_timing_generator_init()` installs `dcn31_tg_funcs` and sets timing limits such as minimum blanking and sync widths.
- `optc31_set_odm_combine()` programs ODM input segment selection, memory mask, segment width, horizontal timing division, and `opp_count`.
- `optc31_enable_crtc()`, `optc31_disable_crtc()`, and `optc31_immediate_disable_crtc()` control OTG/VTG enable state and clock-busy waits.
- `optc31_set_drr()` programs min/max/mid vertical totals and manual trigger state for DRR.
- `optc3_init_odm()`, `optc31_read_otg_state()`, and `optc31_read_reg_state()` provide common ODM reset and diagnostic register snapshots.

## Control Flow
Construction flows through `dcn31_timing_generator_init()`, which assigns the timing-generator vtable. Runtime display enable selects the current OPP as segment 0, enables VTG first, then enables OTG through a register sequence. Disable clears all segment selectors, clears ODM memory, disables OTG/VTG, waits for OTG idle, and clears underflow. DRR setup validates nonzero min/max totals, writes optional mid-frame behavior, programs min/max totals through the vtable, then sets TRIGA manual-trigger masking.

## Dependencies
The file depends on `dcn31_optc.h`, DCN30/DCN10 OPTC helpers, `reg_helper.h` register macros, `dc.h`, and `dcn_calc_math.h`. It reuses many older helper implementations through `dcn31_tg_funcs`, including timing validation/programming, locking, CRC, DSC, GSL, and vtotal helpers.

## Integration Points
The timing-generator vtable is consumed by resource and hardware-sequencing code through `struct timing_generator`. ODM programming integrates with OPP pipe selection, DSC width programming, and timing division. DRR and manual trigger paths integrate with VRR/Freesync programming. Readback helpers feed debug/state capture paths that need `dcn_otg_state` and `dcn_optc_reg_state`.

## Risks
ODM memory mask calculation assumes fewer than six pipes and has special cases for memory count per OPP; incorrect segment width or OPP ids can over- or under-allocate ODM memory. Disable paths directly clear source select and memory config, so ordering matters around active streams. DRR values are programmed as `value - 1`, making zero validation important. The full register-state reader assumes all listed registers exist in the instantiated register table.

## Test/Build Signals
Build signals include successful resolution of all `REG_*` fields and `timing_generator_funcs` members. Runtime signals include stable CRTC enable/disable, no OPTC underflow after disable, correct ODM combine behavior for 2- and 4-segment modes, working DRR min/max/mid changes, and valid debug state dumps.
