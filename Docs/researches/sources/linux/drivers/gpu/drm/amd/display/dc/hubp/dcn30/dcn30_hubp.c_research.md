# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn30/dcn30_hubp.c

## Purpose

This file implements the DCN 3.0 HUBP backend. It builds on DCN20/DCN21 helpers while adding DCN3 VM aperture behavior, RGBE-alpha and alpha-plane surface address support, NUM_PKRS tiling, expanded DCC independent block controls, hardware-only DMDATA attributes, DMDATA VM deadline programming, full register-state dumping, and DCN30 vtable wiring.

## Important APIs and Data Structures

- `hubp3_construct()` initializes a `struct dcn20_hubp`-layout object with DCN30 function pointers and register tables.
- `hubp3_set_vm_system_aperture_settings()` programs aperture low/high and L1 TLB controls, similar to DCN21.
- `hubp3_program_surface_flip_and_addr()` programs flip type, conditional VMID, stereo sync fields, TMZ fields, and address/meta registers for graphics, progressive video, stereo with alpha planes, and `PLN_ADDR_TYPE_RGBEA`.
- `hubp3_program_tiling()` adds `NUM_PKRS` to DCN3 address config and programs swizzle, meta-linear, and pipe-aligned tiling.
- `hubp3_clear_tiling()`, `hubp3_dcc_control()`, and `hubp3_dcc_control_sienna_cichlid()` manage DCN3 DCC fields with luma/chroma independent block sizes.
- `hubp3_dmdata_set_attributes()` programs DMDATA only in hardware mode and uses `SURFACE_UPDATE_LOCK` around DMDATA address/update programming.
- `hubp3_program_surface_config()` applies Sienna Cichlid DCC handling, DCN3 tiling, and reused DCN2 size/rotation/pixel-format helpers.
- `hubp3_program_deadline()` reuses DCN2 deadline programming and adds `REFCYC_PER_VM_DMDATA`.
- `hubp3_read_state()` and `hubp3_read_reg_state()` read decoded and raw register state respectively.
- `hubp3_setup()` reuses DCN2 vready and DCN21 requestor behavior before DCN3 deadline programming.
- `hubp3_init()` sets the DCN21 ECO debug bit, clears `HUBP_TTU_DISABLE`, and resets cached HUBP state.

## Control Flow

Plane setup uses DCN30 surface config for DCC/tiling and DCN2 helpers for size, rotation, and format. Mode setup enters `hubp3_setup()`, which performs vready handling, requestor programming through the DCN21 helper, and deadline programming with the DMDATA VM addition. Surface flips program control fields first, conditionally update VMID only for non-immediate flips, then write meta/high/low surface addresses in latch-safe order. Readback paths either populate decoded `dcn_hubp_state` or a raw `dcn_hubp_reg_state` snapshot.

## Dependencies

The file includes `dcn30_hubp.h`, `dm_services.h`, `dce_calcs.h`, `reg_helper.h`, `basics/conversion.h`, `dcn20/dcn20_hubp.h`, and `dcn21/dcn21_hubp.h`. It depends on DCN20 helpers for size, rotation, pixel format, cursor, DMDATA load/status, triple buffering, blanking, clock, underflow, and interdependent setup, plus DCN21 requestor programming. It also depends on DCN30 register fields declared through DCN2+ header layers.

## Integration Points

The `dcn30_hubp_funcs` table is the generic display-core entry point for DCN30 HUBP instances. The file integrates with DML timing through DCN21/DCN20 helpers, with plane programming through DCN30 address/DCC/tiling paths, with diagnostics through raw register-state dumps, and with cursor/DMDATA/triple-buffer features through reused DCN2 functions.

## Risks

- `hubp3_program_surface_flip_and_addr()` skips VMID updates for immediate flips, unlike DCN20; callers must supply sequencing that keeps VMID valid.
- Stereo and RGBE-alpha paths program alpha surface and alpha meta registers; incomplete address structs can silently break out before programming.
- DMDATA support is hardware-only in `hubp3_dmdata_set_attributes()`; software DMDATA expectations from DCN20 do not apply even though the vtable still exposes `dmdata_load`.
- `hubp3_read_reg_state()` reads many optional registers unconditionally; using this function with an incomplete register table would be unsafe.
- DCN3 DCC block-size fields differ from DCN1/DCN2 64B flags, so reusing older DCC assumptions can misprogram compression.

## Test and Build Signals

Build success should validate DCN30 fields such as `NUM_PKRS`, `PRIMARY_SURFACE_DCC_IND_BLK`, chroma DCC block fields, `DCN_DMDATA_VM_CNTL`, and raw state registers. Runtime tests should cover graphics, video, stereo-alpha, and RGBE-alpha flips; immediate and non-immediate VMID behavior; DCC block-size variants; DMDATA hardware mode; full register-state readback; no underflows during mode set; and correct TTU enablement after init.
