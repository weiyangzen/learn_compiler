# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/hw_shared.h

## Purpose
Defines common constants, color/math structures, LUT payloads, pipe topology snapshots, test-pattern enums, and audio channel bit layout shared by AMD DC virtual hardware block interfaces.

## Important APIs/Data Structures
Key limits include `MAX_PIPES`, `MAX_LINKS`, `MAX_LINK_ENCODERS`, `MAX_DWB_PIPES`, and HPO DP2 encoder counts. `pipe_topology_*` captures recent pipe layout snapshots. `pwl_params`, `pwl_result_data`, `tetrahedral_params`, and `dc_rgb` describe programmable 1D and 3D color LUT data. Color-processing enums cover line-buffer depth, CSC adjustment, degamma, gamut remap, regamma, DSC mode, LUT RAM selection, and test patterns. `union audio_cea_channels` maps CEA speaker bits to channels.

## Control Flow
This is a pure declaration header. Runtime flow is created by consumers that allocate arrays using the max constants, fill topology snapshots, and pass LUT/color structs into DPP, OPP, MPC, OPTC, IPP, or stream encoder callbacks.

## Dependencies
Includes `os_types.h`, `fixed31_32.h`, and `dc_hw_types.h`, so most structures depend on fixed-point arithmetic and DC public hardware types.

## Integration Points
Used broadly by hardware block headers in this group, especially `ipp.h`, `mpc.h`, `opp.h`, `stream_encoder.h`, `timing_generator.h`, and `transform.h`.

## Risks
The max constants set array sizes and loop bounds; increasing hardware resources without updating them can truncate state. LUT arrays are large and shape-sensitive, and enum values may be hardware ABI values.

## Test/Build Signals
Build coverage comes from every DC object including these headers. Failures usually surface as compile-time type/size issues or runtime color, topology logging, and audio-channel regressions.
