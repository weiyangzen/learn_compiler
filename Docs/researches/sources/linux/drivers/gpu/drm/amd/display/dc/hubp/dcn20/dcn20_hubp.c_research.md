# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn20/dcn20_hubp.c

## Purpose

This file implements the DCN 2.0 HUBP backend. It extends the DCN10 model for GFX10 tiling, consolidated VM aperture registers, VMID programming, cursor DMDATA, triple buffering, surface GSL flip control, updated blanking behavior, richer cursor state caching, DML validation logging, and DCN20-specific vtable wiring.

## Important APIs and Data Structures

- `hubp2_construct()` initializes `struct dcn20_hubp` and installs `dcn20_hubp_funcs`.
- `hubp2_set_vm_system_aperture_settings()` programs default, low, high, and L1 TLB VM aperture registers using DCN2 address formats.
- `hubp2_program_deadline()`, `hubp2_program_requestor()`, `hubp2_setup()`, and `hubp2_setup_interdependent()` program DLG, TTU, RQ, prefetch, flip, vblank, and QoS fields.
- `hubp2_program_surface_config()` coordinates DCN2 tiling, pitch, rotation, DCC, and pixel format setup.
- `hubp2_program_surface_flip_and_addr()` writes VMID and surface/meta addresses for graphics, progressive video, and stereo.
- `hubp2_cursor_set_attributes()` and `hubp2_cursor_set_position()` update hardware registers and mirror cursor state into `hubp->att`, `hubp->pos`, and `hubp->cur_rect`.
- `hubp2_dmdata_set_attributes()`, `hubp2_dmdata_load()`, and `hubp2_dmdata_status_done()` support hardware and software DMDATA paths.
- `hubp2_enable_triplebuffer()`, `hubp2_is_triplebuffer_enabled()`, and `hubp2_set_flip_control_surface_gsl()` expose flip-control features.
- `hubp2_validate_dml_output()` reads registers back and logs mismatches against DML expectations.

## Control Flow

DCN20 setup first handles vready timing, then requestor programming, then deadline programming. Interdependent setup writes prefetch and flip timing registers that are shared across pipe timing calculations. Surface config uses the GFX10 tiling subset, then delegates size, rotation, and format programming. Surface flips program the flip type and VMID before writing meta and surface addresses in latch-safe order. DMDATA hardware mode locks surface updates while toggling DMDATA and programming an address; software mode toggles software update fields and streams data through `DMDATA_SW_DATA`.

## Dependencies

The file includes `dcn20_hubp.h`, `dm_services.h`, `dce_calcs.h`, `reg_helper.h`, and `basics/conversion.h`. It reuses DCN10 helpers declared in the DCN10 header, such as cursor pitch mapping, viewport programming, reset, init, blank status, soft reset, and flip interrupt support. It depends on DML structures, register helper macros, `dc_fixpt` helpers, PSR stream metadata used by cursor rectangle tracking, and logging macros.

## Integration Points

The `dcn20_hubp_funcs` table is the integration surface for the generic display core. It connects plane programming, cursor programming, DMDATA, triple-buffer state, DML validation, readback, underflow clearing, VM aperture programming, and flip control to DCN20 register operations. It also keeps compatibility with common DCN10 behavior by reusing shared functions where DCN20 did not need a new implementation.

## Risks

- The DCN20 tiling path intentionally ignores deprecated GFX10 fields; using DCN10 assumptions for banks, shader engines, or RB alignment would be misleading.
- Surface flips always update `VMID_SETTINGS_0`; incorrect VMID from the plane address can route memory requests through the wrong VM context.
- DMDATA hardware mode relies on `SURFACE_UPDATE_LOCK` sequencing; missing unlocks would stall surface updates.
- Cursor position code divides by pixel clock and scales with fixed-point ratios, so invalid timing data can affect register programming.
- `hubp2_set_blank_regs()` waits much longer than DCN10; timeout behavior is important on power-gated or nonresponsive hardware.

## Test and Build Signals

Compile signals include valid DCN20 register fields, DMDATA fields, and vtable members. Runtime signals include correct graphics/video/stereo flips, VMID behavior, DMDATA completion, triple-buffer toggling, surface GSL control, no unexpected underflows during mode set, and useful logs from `hubp2_validate_dml_output()`. Coverage should include software and hardware DMDATA, PSR cursor rectangle updates, blank/unblank, DCC on/off, and DML mismatch diagnostics.
