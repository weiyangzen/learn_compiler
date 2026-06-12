# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/dce_calcs.h

## Purpose
`dce_calcs.h` is the DCE bandwidth and watermark calculation interface. It defines static DCE IP parameters, board/VBIOS parameters, large intermediate calculation storage, and the public functions used to initialize and run DCE bandwidth validation.

## Important APIs/data structures
`enum bw_calcs_version` distinguishes supported ASIC calculation profiles. `enum bw_defines` encodes many spreadsheet-derived symbolic values: yes/no, tiling modes, underlay modes, stereo modes, memory types, voltage levels, orientation, and validation failure reasons.

`struct bw_calcs_dceip` contains static IP capabilities and constants such as port/DRAM bandwidth percentages, cursor limits, DMIF buffer sizes, scaler efficiencies, line-buffer sizes, request efficiencies, chunk sizes, scatter/gather behavior, and writeback buffer sizes.

`struct bw_calcs_vbios` contains board-level inputs such as memory type, channel count/width, clock levels, voltage-dependent max clocks, latencies, scatter/gather enable, spread percentage, cursor width, compression rate, blackout timing, and request-slot reservation.

`struct bw_calcs_data` is a large scratch structure with global and per-surface arrays for source dimensions, scaling, rotations, compression, request bandwidths, buffer sizes, watermarks, stutter behavior, latency margins, and clock requirements.

The public APIs are `bw_calcs_init` and `bw_calcs`.

## Control flow
`bw_calcs_init` fills DCE IP and VBIOS structures from ASIC identity and board data. `bw_calcs` consumes DC context, static inputs, pipe array/count, and writes a `dce_bw_output` if the configuration is supported.

## Dependencies
The header includes `bw_fixed.h` and forward-declares `pipe_ctx`, `dc`, `dc_state`, and `dce_bw_output`. It also references `struct hw_asic_id` and `dc_context` via included or surrounding DC types.

## Integration points
`core_types.h` embeds `dce_bw_output` and includes this header. Resource validation calls the calculation path to determine DCE watermarks, clocks, and support decisions.

## Risks
The structure mirrors legacy spreadsheet logic and uses many fixed-size arrays keyed by `maximum_number_of_surfaces`. Unit consistency is critical because many fields are MHz, microseconds, bytes, or ratios encoded as `bw_fixed`. Duplicate field names in the source text, such as repeated `number_of_dram_channels`, are build-sensitive.

## Test/build signals
Build signals include successful compilation of DCE bandwidth implementations and resource validation. Runtime/test signals should compare expected validation results, watermarks, and clocks for representative multi-display, underlay, FBC, rotation, scaling, and writeback configurations.
