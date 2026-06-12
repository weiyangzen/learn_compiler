# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/compressor.h

## Purpose
`compressor.h` defines the display compressor abstraction for framebuffer compression (FBC). It provides compression-ratio enums, physical address handling, address/pitch programming inputs, compressor capabilities/options, and requested compressed-size structures.

## Important APIs/data structures
`enum fbc_compress_ratio` lists invalid, 1:1, 2:1, 4:1, and 8:1 compression ratios. `union fbc_physical_address` exposes an address either as low/high parts or a 64-bit value. `struct compr_addr_and_pitch_params` identifies a compressor instance and source view size. `enum fbc_hw_max_resolution_supported` declares hard-coded maximum dimensions for normal and scatter/gather paths.

`struct compressor_funcs` provides `power_up_fbc`, `enable_fbc`, `disable_fbc`, invalidation-trigger programming, surface address/pitch programming, and hardware enabled-state query. `struct compressor` stores context, attached controller instance, enable state, option bitfields, compressed surface address, panel/memory geometry, allocation sizes, LPT channels, and minimum compression ratio.

`struct fbc_input_info` captures sizing and active-target inputs. `struct fbc_requested_compressed_size` reports preferred/minimum sizes, alignments, and framebuffer-pool placement flags.

## Control flow
The expected flow is to calculate the compressed buffer size, power up the compressor, set surface address and pitch for the selected controller instance, enable FBC, program invalidation triggers, and query hardware state as needed. Disable paths clear FBC through the vtable.

## Dependencies
The header includes graphics object IDs and BIOS parser interface definitions and relies on `dc_context` from included display core types.

## Integration points
FBC interacts with plane/source dimensions, controller instance ownership, memory allocation, and panel characteristics. It is a resource-level service used by display power/bandwidth paths rather than a per-pipe data processing block.

## Risks
Incorrect buffer sizing, alignment, or physical address programming can corrupt compressed surfaces. The `attached_inst` convention relies on controller IDs plus instance numbering, so off-by-one ownership bugs are possible. Compression limits differ for scatter/gather and normal modes.

## Test/build signals
Build signals are vtable implementation coverage for DCE compressor variants. Runtime signals include enabling/disabling FBC on embedded panels, correct invalidation on updates, no visual corruption, and correct behavior when source dimensions exceed supported limits.
