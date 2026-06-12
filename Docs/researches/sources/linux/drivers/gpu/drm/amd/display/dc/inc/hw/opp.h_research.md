# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/opp.h

## Purpose
Declares the Output Pixel Processor interface for formatting composed pixels for display output, including clamping, bit-depth reduction, dithering, stereo, pattern generation, DPG blanking, and OPP register debug.

## Important APIs/Data Structures
`clamping_range` and `clamping_and_pixel_encoding_params` control output clamping and encoding. `bit_depth_reduction_params` packs truncation, spatial dithering, temporal dithering, randomization, and seed controls. Gamma helper types describe fixed-point PWL data. `output_pixel_processor` stores context, instance, regamma params, MPC tree params, pending disconnect flags, and callback table. `oppbuf_params` describes segmentation, overlap, repetition, and padded pixels. `opp_funcs` covers formatter programming, dynamic expansion, bit-depth reduction, underlay range, destroy, stereo, pipe clock, display pattern generator, DPG blank state/color, left-edge extra pixel, and register state readback.

## Control Flow
After MPC produces an output, OPP callbacks program pixel format/depth, optional pattern or blank generation, stereo/clock state, and read back status for debugging.

## Dependencies
Includes `hw_shared.h`, `dc_hw_types.h`, `transform.h`, and `mpc.h`.

## Integration Points
OPP bridges MPC composition to OPTC timing. Resource topology stores an `mpc_tree` per OPP.

## Risks
Bitfield values encode hardware modes; invalid combinations can cause banding, wrong quantization, or blanking issues. Segmentation settings must match ODM/MSO topology.

## Test/Build Signals
Signals include formatter output, dithering quality, pattern generator behavior, stereo output, DPG blanking, and OPP register dumps.
