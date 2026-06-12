# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn401/dcn401_hubp.c

## Purpose
This source implements DCN 4.01 HUBP behavior. It shifts important programming paths to DML2 register structs, adds HUBP 3DLUT fetch/load control, adds mcache and split-coordinate programming, and customizes surface flip, tiling, size, viewport, cursor position, state readback, MALL selection, and unbounded cursor request behavior.

## Important APIs/Data Structures
Major APIs include 3DLUT helpers (`hubp401_program_3dlut_fl_addr`, `hubp401_program_3dlut_fl_config`, `hubp401_enable_3dlut_fl`, `hubp401_get_3dlut_fl_done`), DML2 setup helpers (`hubp401_setup`, `hubp401_program_requestor`, `hubp401_program_deadline`, `hubp401_setup_interdependent`), surface helpers (`hubp401_program_surface_flip_and_addr`, `hubp401_program_surface_config`, `hubp401_clear_tiling`), mcache programming, cursor positioning, state readback, and construction. It consumes `dml2_dchub_per_pipe_register_set`, `dml2_display_rq_regs`, `dml2_display_dlg_regs`, `dml2_display_ttu_regs`, `dml2_hubp_pipe_mcache_regs`, `dc_3dlut_dma`, and `dc_plane_address`.

## Control Flow
The 3DLUT path maps DC color-management size, swizzle, and pixel format enums into HUBP width, mode, addressing, format, crossbar, bias, scale, TMZ, and address registers. The setup path computes `HUBP_VREADY_AT_OR_AFTER_VSYNC`, programs request sizing/expansion, then writes DLG/TTU timing. Surface flip programming handles graphics, video, stereo, and RGBE addresses and respects high-before-low latch ordering. State readback gathers requester, DLG, TTU, surface, clock, address, and control registers into `dcn_hubp_state`.

## Dependencies
It includes `dm_services.h`, `dce_calcs.h`, `reg_helper.h`, `basics/conversion.h`, `dcn401_hubp.h`, and `dal_asic_id.h`. It reuses DCN2/DCN3/DCN31/DCN32 helpers in `dcn401_hubp_funcs`, especially cursor attributes and SubVP/phantom handling.

## Integration Points
`hubp401_construct` installs the DCN401 function table. The file integrates with DML2 timing output, color-management 3DLUT DMA, MALL/MCACHE programming, common plane address flows, cursor MI parameters, and debug/state-dump paths.

## Risks
Address programming is order-sensitive and silently skips zero addresses. DML2 register struct layout must match hardware fields. `hubp401_program_size` asserts that chroma pitch is nonzero because zero can hang the system. 3DLUT enum mappings default to debugger breaks for unsupported formats, so callers must validate config. Cursor position math depends on recout, viewport, reference clock, pixel clock, and fixed-point scale.

## Test/Build Signals
Build must expose all DCN401 fields in the mask list and DML2 types. Runtime signals include correct flips for graphics/video/stereo/RGBE, valid 3DLUT load completion, stable DML2 timing programming, no chroma-pitch hangs, correct mcache split behavior, and meaningful `hubp401_read_state` dumps.
