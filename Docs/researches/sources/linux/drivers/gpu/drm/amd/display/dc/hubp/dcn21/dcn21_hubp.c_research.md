# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn21/dcn21_hubp.c

## Purpose

This file implements the DCN 2.1 HUBP backend. It extends the DCN20 model with host-VM deadline workaround handling, VM group request programming, a DCN21 aperture setup path, a duplicated viewport writer, DMUB-assisted surface flip workaround support, DCN21 DML validation, and DCN21 initialization bits.

## Important APIs and Data Structures

- `hubp21_construct()` initializes `struct dcn21_hubp`, installs `dcn21_hubp_funcs`, and stores register/shift/mask pointers.
- `apply_DEDCN21_142_wa_for_hostvm_deadline()` applies the host-VM deadline workaround by only tightening selected non-double-buffered VM deadline registers.
- `hubp21_program_deadline()` runs DCN20 deadline programming and then applies the DCN21 workaround.
- `hubp21_program_requestor()` writes requestor fields, using `VM_GROUP_SIZE` in place of DCN20 `MPTE_GROUP_SIZE` for luma and no chroma VM group field.
- `hubp21_set_vm_system_aperture_settings()` programs only aperture low/high and L1 TLB controls.
- `hubp21_validate_dml_output()` logs DML mismatches, including DCN21 host-VM deadline fields.
- `program_surface_flip_and_addr()` writes a prepared `struct surface_flip_registers` to hardware.
- `dmcub_PLAT_54186_wa()` packages selected flip registers into a DMUB command for a platform workaround.
- `hubp21_program_surface_flip_and_addr()` builds `surface_flip_registers` from graphics, video, or stereo plane addresses and either writes directly or invokes the DMUB workaround.
- `hubp21_init()` writes HUBPREQ debug bit 26 and resets common HUBP state.

## Control Flow

Mode setup calls `hubp21_setup()`, which applies DCN20 vready logic, local requestor programming, and deadline programming with the host-VM workaround. The workaround reads current non-double-buffered VM deadline registers and updates them only if uninitialized or less aggressive than requested, then always programs chroma flip timing fields. Surface flips first normalize the plane address into `surface_flip_registers`, then either send a DMUB workaround command for progressive video when debug enables it, or call the direct register writer.

## Dependencies

The file includes `dcn10/dcn10_hubp.h`, `dcn21_hubp.h`, `dm_services.h`, `reg_helper.h`, and `dc_dmub_srv.h`. It relies on DCN20 helpers for vready, setup-interdependent, DMDATA, cursor attributes, triple buffering, and flip GSL control. It also depends on DMUB command definitions, `dc_wake_and_execute_dmub_cmd()`, DML structs, and register helper macros.

## Integration Points

The `dcn21_hubp_funcs` table presents DCN21 to the generic display core. It integrates DML timing with the host-VM workaround, supports DMUB-mediated surface flips under `hubp->ctx->dc->debug.enable_dmcub_surface_flip`, and shares many DCN1/DCN2 paths for blanking, DCC, cursor position, readback, and underflow handling.

## Risks

- The DEDCN21-142 workaround intentionally avoids increasing non-double-buffered VM deadline values during mode changes; changing this logic can cause underflows or visible corruption around flips/mode switches.
- The DMUB workaround path only sends a subset of flip fields and is gated to progressive video; differences from direct register programming need careful validation.
- `hubp21_program_surface_flip_and_addr()` breaks to debugger for a zero graphics base address, while some other address types simply break out; invalid address handling is not uniform.
- The local viewport writer duplicates `min_set_viewport()`, increasing maintenance risk if viewport semantics change elsewhere.
- The vtable uses `hubp1_program_surface_config()` rather than DCN2 surface config, so generation assumptions must be explicit.

## Test and Build Signals

Compile success should validate DCN21-specific fields such as `VM_GROUP_SIZE`, `REFCYC_PER_VM_*`, and DMUB command types. Runtime signals include no underflow during host-VM flips and mode changes, correct DML validation logs for VM deadline fields, correct direct and DMUB-assisted surface flips, proper aperture programming, and successful initialization of HUBPREQ debug bit 26. Tests should cover graphics, video, stereo, immediate vs non-immediate flips, and debug-enabled DMUB flip routing.
