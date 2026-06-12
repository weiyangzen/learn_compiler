# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn10/dcn10_optc.c

## Purpose
This source implements the DCN1.0 timing generator/OPTC behavior: timing validation and programming, global sync setup, vertical interrupts, blanking, CRTC enable/disable, lock/unlock, reset triggers, dynamic refresh rate, test patterns, stereo control, hardware timing readback, underflow handling, CRC configuration/readback, and function-table initialization.

## Important APIs/Data Structures
- Public APIs include `optc1_program_timing()`, vertical interrupt setup functions, `optc1_set_vtg_params()`, `optc1_set_blank()`, `optc1_enable_optc_clock()`, `optc1_disable_crtc()`, `optc1_validate_timing()`, lock/unlock and reset-trigger helpers, `optc1_set_drr()`, `optc1_set_vtotal_min_max()`, `optc1_get_crc()`, `optc1_configure_crc()`, `optc1_get_hw_timing()`, `optc1_read_otg_state()`, and `dcn10_timing_generator_init()`.
- Static helpers include `apply_front_porch_workaround()`, stereo enable/disable helpers, manual trigger helpers, `optc1_enable_crtc()`, and `optc1_set_test_pattern()`.
- `dcn10_tg_funcs` is the `struct timing_generator_funcs` vtable installed into `optc1->base.funcs`.
- Core data types include `struct optc`, `struct timing_generator`, `struct dc_crtc_timing`, `struct drr_params`, `struct crc_params`, `struct crtc_position`, and OTG readback structures.

## Control Flow
Timing programming copies and patches the requested timing, writes horizontal and vertical totals/sync/blanking registers, updates min/max vtotal, configures interlace and start-point behavior, programs global sync and VTG parameters, then selects horizontal timing division based on 4:2:0/DSC container rules or ODM count. Validation rejects unsupported 3D formats, interlace for DCN10, totals beyond masks, insufficient blanking, and too-small sync widths. DRR programming sets mid/min/max vtotal controls and configures manual flow trigger. CRC setup validates the timing generator is enabled, optionally resets/clears state, writes window coordinates, selects a CRC engine, and enables CRC; readback returns component signatures only when CRC is enabled.

## Dependencies
The file includes display core headers and `reg_helper.h` through the implementation context. It depends on generated OTG/ODM/VTG register tables, register helper macros, trace macros, display timing enums, static-screen event masks, color/depth/test-pattern definitions, and kernel timing/wait behavior.

## Integration Points
Generation resource code calls `dcn10_timing_generator_init()` after allocating an `optc`. Higher display code interacts through `timing_generator_funcs` for modesets, blanking, DRR, CRC capture, stereo, and synchronization. DCN20/DCN201/DCN30/DCN301 reuse many `optc1_*` helpers in their own vtables.

## Risks
The file directly programs hardware timing; off-by-one or porch calculations can break modes. `apply_front_porch_workaround()` mutates timing before programming. Interlace is rejected by DCN10 validation even though some programming paths contain interlace handling. CRC only supports configured engines and requires TG enabled. Several TODOs remain around horizontal count by two and test-pattern naming. Register waits can time out if hardware state does not transition.

## Test/Build Signals
Build coverage comes from compiling DCN10 and later OPTC users. Runtime signals include successful modesets, correct vblank counters and scanout positions, no underflow after blank/unblank, DRR changes taking effect, CRC enable/readback working, timing readback matching programmed modes, and synchronization/reset-trigger tests passing.
