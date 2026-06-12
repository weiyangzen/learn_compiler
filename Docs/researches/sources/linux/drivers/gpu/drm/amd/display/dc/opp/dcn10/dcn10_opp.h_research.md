# Research: sources/linux/drivers/gpu/drm/amd/display/dc/opp/dcn10/dcn10_opp.h

## Purpose
This header declares the DCN1.0 OPP register layout, shift/mask field lists, object structure, and public functions used by the AMD display format/output pixel processor layer.

## Important APIs/Data Structures
- `TO_DCN10_OPP()` casts `struct output_pixel_processor` to `struct dcn10_opp`.
- `OPP_REG_LIST_DCN()` and `OPP_REG_LIST_DCN10()` enumerate FMT, OPPBUF, and OPP_PIPE registers.
- `OPP_COMMON_REG_VARIABLE_LIST` defines register members used by DCN1 OPP and later inherited generations.
- `OPP_MASK_SH_LIST_DCN()` and `OPP_MASK_SH_LIST_DCN10()` enumerate fields for truncation, spatial dither, random seeds, pixel encoding, clamping, dynamic expansion, 4:2:0 memory, stereo override, OPPBUF dimensions, segmentation, and pipe clock enable.
- `struct dcn10_opp_registers`, `struct dcn10_opp_shift`, `struct dcn10_opp_mask`, and `struct dcn10_opp` define the register metadata and OPP object.
- Declared functions provide construction, format programming, bit-depth reduction, stereo, clock control, destruction, and register-state readback.

## Control Flow
The header provides macro-expanded register metadata consumed by generated ASIC tables. At runtime the constructor stores pointers to those tables, and the C implementation uses the field lists through register helper macros to program hardware.

## Dependencies
The file includes `opp.h` and relies on DC display core types such as `struct output_pixel_processor`, `struct dc_context`, `struct bit_depth_reduction_params`, `struct clamping_and_pixel_encoding_params`, `struct dc_crtc_timing`, and `struct dcn_opp_reg_state`. It also relies on register-list helper macros such as `SRI` and C `container_of`.

## Integration Points
DCN10 resource code includes this header to instantiate OPP blocks and expose `opp_funcs` behavior through `output_pixel_processor`. DCN20 and DCN35 headers include it to extend the base register and field layout.

## Risks
Macro-based register definitions must match generated hardware headers exactly. The common register list includes `OPPBUF_CONTROL1` and `OPP_PIPE_CRC_CONTROL` variables even though DCN10 register list entries focus on the base DCN set, so table completeness is hardware-generation-sensitive. Any field rename or missing generated macro will fail compilation or produce incorrect register programming.

## Test/Build Signals
Successful compilation of DCN10 and dependent DCN20/DCN35 OPP code validates macro availability. Modesetting tests with multiple pixel encodings, bit depths, dithering, and stereo timing validate runtime behavior.
