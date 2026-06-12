# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator_v.c

## Purpose
This file implements the DCE11 underlay/video timing generator using the `CRTCV_*` register block. It supports enabling, disabling, blanking, timing programming, colors, vblank waits, frame count reads, and limited advanced request behavior for the underlay pipe.

## Important APIs and Data Structures
- Exports `dce110_timing_generator_v_construct()`.
- Defines the underlay `dce110_tg_v_funcs` timing-generator vtable.
- Reuses `struct dce110_timing_generator` as the object storage and sets `controller_id` to `CONTROLLER_ID_UNDERLAY0`.
- Uses `struct dc_crtc_timing`, `struct tg_color`, and the shared timing-generator function contract.

## Control Flow
Enable programming clears master update mode, writes the underlay master-enable register, and returns true without BIOS mediation. Disable clears master enable and disable-point control. Blanking toggles `CRTC_BLANK_DATA_EN`; colors write black, overscan, and blank-data color registers.

Direct timing programming writes horizontal/vertical totals, blanking windows, sync widths, sync polarities, and interlace control. If the caller requests VBIOS timing, `dce110_timing_generator_program_timing_generator()` from the base DCE110 path is used instead. Vblank wait logic polls `CRTCV_STATUS`; counter movement reads `CRTCV_STATUS_POSITION` twice. Timing sync and reset-trigger callbacks log unsupported errors for the underlay pipe.

## Dependencies
- DCE11 register headers and common `dm_services.h` helpers.
- Shared DCE110 timing validation and BIOS timing path from `dce110_timing_generator.c`.
- Logger access through the DC context.

## Integration Points
- Constructed for the underlay timing path, not normal display controllers.
- Shares validation and two-pixels-per-container logic with DCE110.
- Works alongside underlay memory input, transform, CSC, and regamma files in this group.

## Risks
- `.get_position` is intentionally NULL in the vtable, while this file provides its own counter-moving implementation; generic callers must not assume position support.
- Timing synchronization and reset-trigger APIs are unsupported and only log errors.
- The visible source contains duplicated tokens in blanking/color sections and uses `mmCRTC_CONTROL` in one early-control helper despite programming `CRTCV_CONTROL` fields.
- Enable path writes `mmCRTCV_MASTER_UPDATE_MODE` twice, including where a lock register may have been intended.

## Test and Build Signals
- Build signal is compilation with DCE110 underlay support.
- Runtime signals include underlay mode programming, blank/unblank transitions, frame counter movement, and correct color fill during blanking.
- No tests were run for this research pass.
