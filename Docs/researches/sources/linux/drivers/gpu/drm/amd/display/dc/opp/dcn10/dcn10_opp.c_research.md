# Research: sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn10/dcn10_opp.c

## Purpose
This source implements the DCN1.0 Output Pixel Processor behavior for format programming, bit-depth reduction, clamping, pixel encoding, dynamic expansion, stereo OPP buffer setup, pipe clock control, register readback, construction, and destruction.

## Important APIs/Data Structures
- Public functions include `opp1_program_bit_depth_reduction()`, `opp1_set_dyn_expansion()`, `opp1_program_fmt()`, `opp1_program_stereo()`, `opp1_pipe_clock_control()`, `opp1_read_reg_state()`, `opp1_destroy()`, and `dcn10_opp_construct()`.
- Static helpers include `opp1_set_truncation()`, `opp1_set_spatial_dither()`, `opp1_set_pixel_encoding()`, `opp1_set_clamping()`, and `opp1_program_clamping_and_pixel_encoding()`.
- `dcn10_opp_funcs` is the `struct opp_funcs` vtable installed into `output_pixel_processor.base.funcs`.
- The implementation operates on `struct dcn10_opp`, `struct bit_depth_reduction_params`, `struct clamping_and_pixel_encoding_params`, `struct dc_crtc_timing`, and `struct dcn_opp_reg_state`.

## Control Flow
`opp1_program_fmt()` optionally releases 4:2:0 map memory power force, then programs truncation/spatial dither before clamping and pixel encoding because dithering is affected by source selection. Dynamic expansion first disables expansion, returns if disabled by policy, then enables 8-bit or 10/12-bit to 12-bit expansion for HDMI, DisplayPort, MST, or virtual signals. Stereo programming computes active width and vertical spaces from timing, zeroes values when disabled, clears stereo override, and programs OPPBUF 3D parameters depending on frame-alternate mode. Construction initializes context, instance, function table, and register metadata pointers.

## Dependencies
The file includes `core_types.h`, `dm_services.h`, `dcn10_opp.h`, and `reg_helper.h`. It depends on register helper macros (`REG_UPDATE`, `REG_SET`, `REG_READ`), DC color/depth/signal enums, timing definitions, debug flag `force_chroma_subsampling_1tap`, and kernel allocation cleanup via `kfree`.

## Integration Points
Resource construction calls `dcn10_opp_construct()` with generated register tables. Display pipe code invokes the installed `opp_funcs` through `struct output_pixel_processor` to program format conversion before data reaches timing/output blocks. Register state readback feeds diagnostics or debug state capture.

## Risks
Spatial dither programming accepts only expected depth encodings when frame-random mode is active; invalid flags return early after disabling dither state. Pixel encoding behavior can be overridden globally by `force_chroma_subsampling_1tap`, which changes chroma filter mode. `opp1_program_stereo()` contains TODOs around `space2_size`, stereo sync override, and dummy data programming, so 3D formats are a risk area. Destructor assumes the OPP was heap-allocated as `struct dcn10_opp`.

## Test/Build Signals
Build signals include successful compilation and linkage of DCN10 OPP resources. Runtime signals include correct RGB/YCbCr output, no color banding regressions after bit-depth changes, correct 4:2:0/4:2:2 modes, valid stereo programming on supported formats, and sensible `dcn_opp_reg_state` dumps.
