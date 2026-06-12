# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn10/dcn10_hubp.c

## Purpose

This file implements the DCN 1.0 HUBP hardware programming backend. HUBP is the display hub pipe block that fetches plane, metadata, cursor, and timing/request data from memory and exposes a `struct hubp_funcs` vtable to the broader AMD display core. The file programs surface format, tiling, pitch, DCC, addresses, VM aperture/context, DLG/TTU deadlines, blanking, cursor state, clock gating, underflow handling, and register readback for DCN10-class hardware.

## Important APIs and Data Structures

- `dcn10_hubp_construct()` initializes a `struct dcn10_hubp`, attaches `dcn10_hubp_funcs`, and stores register, shift, and mask tables.
- `hubp1_program_surface_config()` coordinates DCC, tiling, size, rotation, and pixel format programming.
- `hubp1_program_surface_flip_and_addr()` programs graphics, video progressive, and stereo surface address registers; high address registers are written before low address registers because low-address writes latch the flip.
- `hubp1_program_requestor()`, `hubp1_program_deadline()`, and `hubp1_setup_interdependent()` write DML-produced request, DLG, TTU, prefetch, vblank, and QoS register fields.
- `hubp1_set_vm_system_aperture_settings()` and `hubp1_set_vm_context0_settings()` configure system aperture and context0 page table/fault handling registers.
- `min_set_viewport()`, `hubp1_cursor_set_attributes()`, and `hubp1_cursor_set_position()` program viewport and cursor registers.
- `hubp1_read_state_common()` and `hubp1_read_state()` populate `struct dcn_hubp_state` with current register values for diagnostics.

Key data inputs include `struct dc_plane_address`, `struct dc_tiling_info`, `struct plane_size`, `struct dc_plane_dcc_param`, DML structs `_vcs_dpi_display_*`, `struct vm_system_aperture_param`, `struct vm_context0_param`, and cursor structs.

## Control Flow

Construction installs the DCN10 function table, after which higher display code calls through `hubp->funcs`. Normal plane setup runs through `hubp1_program_surface_config()` for static surface layout, `min_set_viewport()` for visible rectangles, `hubp1_setup()`/`hubp1_setup_interdependent()` for DML timing and request programming, and `hubp1_program_surface_flip_and_addr()` for address latching. Blank/disable paths use `hubp1_set_blank()`, `hubp1_disconnect()`, and `hubp1_disable_control()`. Cursor updates first cache attributes in `hubp->curs_attr`, then position updates compute viewport-relative offsets, rotation/hotspot transforms, visibility clipping, and register writes.

## Dependencies

The file includes `dm_services.h`, `dce_calcs.h`, `reg_helper.h`, `basics/conversion.h`, and `dcn10_hubp.h`. It depends on register helper macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `REG_READ`, `REG_WRITE`, and `REG_WAIT`, plus `log_2`, fixed-point conversion helpers, display core enums, DML register structures, and the `hubp` base interface.

## Integration Points

The main integration point is `static const struct hubp_funcs dcn10_hubp_funcs`, which binds DCN10 implementations into the generic HUBP interface. The constructor is expected to be called by ASIC resource creation code with generated register maps. The functions consume DML output from display mode validation, plane state from the DC plane programming path, cursor state from cursor update paths, and VM aperture settings from memory-management initialization.

## Risks

- Address programming order is critical; writing low address registers before high/meta registers can latch incomplete surface state.
- `hubp1_program_size()` asserts nonzero chroma pitch for video formats because zero chroma pitch can hang the system.
- `hubp1_is_flip_pending()` compares only the graphics earliest-in-use address against `request_address.grph`, which is simple but can be fragile for non-graphics address types.
- Cursor offset math divides by `pixel_clk_khz` and fixed-point scale values; invalid timing or scale inputs can corrupt cursor placement despite assertions.
- VM aperture shifts differ from later DCN generations; mixing DCN10 and DCN2 register formats would produce incorrect aperture ranges.

## Test and Build Signals

Compile coverage should catch missing register fields, struct mismatches, and vtable signature drift. Runtime validation signals include successful plane flips without hangs, correct DML deadline programming, no HUBP underflow bits after mode set, correct cursor visibility during rotation/mirroring/scaling, and sane values from `hubp1_read_state()`. Hardware-oriented tests should include graphics, video progressive, stereo, DCC-enabled and DCC-disabled surfaces, VM-enabled paths, blank/unblank, and flip-pending checks.
