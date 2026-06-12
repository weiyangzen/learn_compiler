# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce110/dce110_timing_generator.c

## Purpose
This is the primary DCE11 CRTC timing-generator implementation. It validates timings, programs timing registers either through BIOS or direct register writes, controls blanking/colors/test patterns, supports dynamic refresh rate, global swap lock, reset triggers, scanout queries, vertical interrupts, and CRC capture.

## Important APIs and Data Structures
- Exports the public DCE110 TG functions declared in `dce110_timing_generator.h`, including `dce110_timing_generator_construct()`.
- Defines the static `dce110_tg_funcs` vtable installed on `struct timing_generator`.
- Uses `struct dce110_timing_generator` for controller id, register offsets, and timing limits.
- Consumes `struct dc_crtc_timing`, `struct drr_params`, `struct dcp_gsl_params`, `struct crc_params`, `struct tg_color`, and `struct crtc_trigger_info`.
- Uses offset macros `CRTC_REG()` and `DCP_REG()` to map base register names to the selected CRTC/DCP instance.

## Control Flow
Construction sets `controller_id`, instance, register offsets, BIOS pointer, maximum totals, and minimum blanking/porch limits. Timing validation rejects null, 3D, interlace, over-limit totals, insufficient horizontal blanking, front porch, or back porch. Full timing programming copies the caller timing, applies the front-porch workaround, builds BIOS timing parameters, calls AtomBIOS `program_crtc_timing`, then programs horizontal count-by-two and advanced request behavior.

Direct blanking programming writes total, vtotal min/max, horizontal blank start/end, and vertical blank start/end registers. Enable/disable paths call BIOS for CRTC master enable and clear update locks. Wait paths poll vertical blank state and stop if counters are not moving. GSL and reset-trigger functions program DCP/CRTC trigger registers for synchronized flips or counter resets. CRC configuration checks the CRTC is enabled, programs window registers for engine 0 or 1, and reads CRC data registers on request.

## Dependencies
- DCE11 register headers and `dm_services.h` bitfield helpers.
- BIOS interfaces through `tg->bp->funcs`.
- Timing generator core contract from `timing_generator.h`.
- DC color, signal, CRC, and timing structures from the broader display core.

## Integration Points
- Base implementation reused directly by DCE60 and referenced by DCE120 for shared validation and some operations.
- Resource constructors pass per-instance offsets so one implementation controls multiple hardware pipes.
- Higher-level DC code calls the `timing_generator_funcs` table during stream enable, mode set, vblank waits, VRR/DRR, CRC debugfs operations, and pipe synchronization.

## Risks
- Several loops wait on hardware state without explicit timeout; they rely on counter movement checks.
- Source visibility shows duplicated function fragments and tokens in some regions, which would be build hazards if present in compiled source.
- Validation blocks interlace and 3D completely, even though some helper code contains interlace fields.
- GSL/reset code is highly register-order-sensitive and uses assumptions such as TriggerB selection and group zero.
- CRC configuration refuses disabled CRTCs, so debug workflows must ensure pipe enablement first.

## Test and Build Signals
- Strong build signal is successful compilation of DCE110 and dependent DCE60/DCE120 timing generator objects.
- Runtime signals include mode-set success, vblank frame counter movement, blank/unblank behavior, DRR range changes, GSL multi-pipe flip synchronization, vertical interrupt placement, and CRC readback.
- No tests were run for this research pass.
