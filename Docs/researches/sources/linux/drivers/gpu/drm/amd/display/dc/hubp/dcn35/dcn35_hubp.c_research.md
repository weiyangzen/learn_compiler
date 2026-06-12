# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubp/dcn35/dcn35_hubp.c

## Purpose
This source implements the DCN 3.5 HUBP specialization. It extends the inherited DCN3/DCN32 behavior with fine-grain clock-gating control and a generation-specific pixel format programming path that includes newer packed/floating/RGBE formats.

## Important APIs/Data Structures
Exported functions are `hubp35_set_fgcg`, `hubp35_init`, `hubp35_program_pixel_format`, `hubp35_program_surface_config`, and `hubp35_construct`. The local `dcn35_hubp_funcs` table uses `hubp35_program_surface_config` and `hubp35_init` while inheriting most other operations from DCN2/DCN3/DCN31 helpers.

## Control Flow
`hubp35_set_fgcg` writes `HUBP_FGCG_REP_DIS` with the inverse of the enable flag. `hubp35_init` calls `hubp3_init`, then applies the display debug setting for DCHUB fine-grain clock gating. Pixel format programming selects crossbar mapping for RGB versus ABGR formats, then maps `surface_pixel_format` values to hardware `SURFACE_PIXEL_FORMAT` encodings; RGBE toggles `ALPHA_PLANE_EN`. Surface configuration sequences DCC control, tiling, size, rotation, and pixel format programming.

## Dependencies
It depends on `dcn35_hubp.h` and `reg_helper.h`. It reuses `hubp3_init`, `hubp3_dcc_control_sienna_cichlid`, `hubp3_program_tiling`, `hubp2_program_size`, and `hubp2_program_rotation`. Its `FN` macro casts shift/mask pointers to DCN35-specific structs.

## Integration Points
`hubp35_construct` installs this function table during DCN35 resource construction. DCN42 repeats similar fine-grain clock-gating and pixel-format logic. The pixel-format function integrates with plane surface programming and must match the rest of the display pipeline's CNVC/IPP format interpretation.

## Risks
Pixel-format encodings are hardware constants; incorrect mapping can cause color channel swaps, invalid scanout, or wrong alpha-plane behavior. Fine-grain clock gating is controlled through debug state and an inverted disable bit, which is easy to misread. The DCN35-specific shift/mask casts require the supplied masks to include `HUBP_FGCG_REP_DIS`.

## Test/Build Signals
Build should validate DCN35 shift/mask struct compatibility and all format enum references. Runtime signals include correct color output for ARGB/ABGR and RGBE formats, no underflow from DCC/tiling setup, and clock-gating behavior following `enable_fine_grain_clock_gating.bits.dchub`.
