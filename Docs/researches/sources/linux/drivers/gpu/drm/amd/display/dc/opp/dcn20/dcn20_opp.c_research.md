# Research: sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn20/dcn20_opp.c

## Purpose
This source extends the DCN1 OPP implementation for DCN2.0 by adding Display Pattern Generator programming, DPG blank/pending queries, blank color programming, 4:2:2 left-edge extra-pixel handling, expanded register readback, and a DCN20 `opp_funcs` vtable.

## Important APIs/Data Structures
- Public APIs include `opp2_set_disp_pattern_generator()`, `opp2_program_dpg_dimensions()`, `opp2_dpg_set_blank_color()`, `opp2_dpg_is_blanked()`, `opp2_dpg_is_pending()`, `opp2_program_left_edge_extra_pixel()`, `opp2_get_left_edge_extra_pixel_count()`, `opp2_read_reg_state()`, and `dcn20_opp_construct()`.
- `dcn20_opp_funcs` inherits DCN1 format, bit-depth, stereo, and clock functions while adding DPG and left-edge callbacks.
- Key data types include `struct dcn20_opp`, `enum controller_dp_test_pattern`, `enum controller_dp_color_space`, `enum dc_color_depth`, `struct tg_color`, and `struct dcn_opp_reg_state`.

## Control Flow
`opp2_set_disp_pattern_generator()` translates requested color depth into DPG bit depth, programs dimensions and offset, then switches on test pattern. Color squares select RGB/YCbCr and VESA/CEA dynamic range; vertical/horizontal bars convert 16-bit source colors to selected bit depth and program two colors; color ramp configures ramp increments; video mode clears DPG state; solid color delegates to blank color programming and enables a horizontal-bars mode. DPG status helpers read `DPG_CONTROL` and `DPG_STATUS`. Left-edge extra-pixel programming computes one extra pixel for secondary 4:2:2/4:2:0 pipes unless one-tap chroma subsampling is forced.

## Dependencies
The file includes `core_types.h`, `dm_services.h`, `dcn20_opp.h`, and `reg_helper.h`. It depends on DCN1 functions from `dcn10_opp.c`, register helper macros, debug flag `force_chroma_subsampling_1tap`, and test-pattern enum definitions.

## Integration Points
DCN20 resource construction calls `dcn20_opp_construct()` and receives an OPP object with both DCN1 format paths and DCN2 DPG paths. Link training and compliance tests can use the DPG callbacks for DisplayPort test patterns. Multi-pipe or chroma-subsampled configurations use the left-edge extra pixel functions during format setup.

## Risks
DPG programming is hardware-specific and mixes color scaling, MSB alignment, and pattern mode selection; mistakes produce compliance-pattern failures. `opp2_dpg_is_blanked()` treats DPG enabled with no pending double buffer as blanked without checking mode value, so callers must know the intended DPG state. Blank color shifts input color by six bits, assuming 10-bit color input. Left-edge logic depends on primary/secondary pipe semantics and debug overrides.

## Test/Build Signals
Build signals include successful linkage with DCN1 OPP helpers. Runtime signals include correct DisplayPort compliance patterns across 6/8/10/12 bpc, DPG pending transitions clearing, correct solid blank color, correct 4:2:2/4:2:0 secondary-pipe sampling, and valid readback of DPG and DSCRM registers.
