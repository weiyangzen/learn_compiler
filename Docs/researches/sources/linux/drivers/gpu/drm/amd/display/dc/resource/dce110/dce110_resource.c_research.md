# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.c

## Purpose
`dce110_resource.c` builds the Display Core resource pool for DCE 11.0 class ASICs, primarily Carrizo and Stoney. It instantiates hardware-facing display blocks, wires them into `struct resource_pool`, sets DC capability fields, and supplies the DCE110 implementation of resource callbacks used by stream validation and commit planning.

## Important APIs and Data Structures
- Public entry point: `dce110_create_resource_pool(num_virtual_links, dc, asic_id)` allocates a `struct dce110_resource_pool` and delegates construction.
- Shared helper: `dce110_resource_build_pipe_hw_param()` computes pixel clock parameters, PLL dividers, bit-depth reduction, and clamping setup for a mapped pipe.
- Shared stream-encoder picker: `dce110_find_first_free_match_stream_enc_for_link()` prefers the link encoder preferred DIG engine but falls back to the first free stream encoder.
- `dce110_resource_pool` wraps the generic `struct resource_pool`.
- Static register tables describe DCE110 timing generators, IPPs, transforms, memory inputs, OPPs, link encoders, stream encoders, AUX/I2C, audio, ABM/DMCU, clock sources, and HWSEQ registers.
- `carrizo_resource_cap`, `stoney_resource_cap`, `plane_cap`, and `underlay_plane_cap` define visible pipe, audio, stream encoder, DDC, and plane capability limits.
- `dce110_res_pool_funcs` is the callback table exposed through `resource_pool->funcs`.

## Control Flow
Creation starts in `dce110_create_resource_pool()`, allocates zeroed storage, and calls `dce110_resource_construct()`. Construction selects resource caps from ASIC revision, writes DC caps/debug defaults, creates DP and PLL clock sources, DMCU, ABM, IRQ service, per-pipe TG/MI/IPP/XFM/OPP blocks, AUX and I2C engines, optional FBC compressor, and a virtual underlay pipe. It then calls generic `resource_construct()` with DCE110 create functions, constructs the HW sequencer, fills plane caps, initializes bandwidth calculation state, and updates bandwidth inputs from PPLIB clocks.

Runtime mapping enters `dce110_add_stream_to_ctx()`: pool resources are mapped, clock resources are mapped, and `build_mapped_resource()` finalizes pipe hardware parameters and info frames. Validation runs through `dce110_validate_bandwidth()`, `dce110_validate_plane()`, and `dce110_validate_global()`. Underlay acquisition is handled by `dce110_acquire_underlay()`, which binds the special underlay pipe to the stream and powers/programs it when it was previously idle.

Destruction is centralized in `dce110_destroy_resource_pool()` and `dce110_resource_destruct()`, freeing each object family in the reverse broad order of construction.

## Dependencies
This file depends on core DC resource interfaces, DCE block constructors/destructors, DCE110 timing/memory/transform/OPP virtual underlay helpers, DCE110 IRQ service, clock and bandwidth calculators, PPLIB clock queries, BIOS register data, and low-level register definitions from DCE 11.0 and GMC 8.2 headers.

## Integration Points
- Used by DC initialization when the ASIC selects DCE110 resources.
- Shares `dce110_resource_build_pipe_hw_param()` and stream encoder selection with newer DCE resource files.
- Calls generic resource helpers such as `resource_construct()`, `resource_map_pool_resources()`, `resource_map_clock_resources()`, `resource_build_info_frame()`, and `resource_reference_clock_source()`.
- Exposes resource callbacks used by higher-level validation, plane acquisition, and stream addition code through `dce110_res_pool_funcs`.
- Updates `dc->caps`, `dc->debug`, `dc->check_config`, `dc->fbc_compressor`, and DCE bandwidth state.

## Risks
- Construction is long and manually ordered; missing cleanup for a newly added resource can leak on partial failures.
- Clock-level indexing assumes non-empty PPLIB results and uses fractional index positions, so bad clock tables can corrupt bandwidth inputs.
- Underlay support has strict format and ordering assumptions: video surfaces must be secondary, no larger than 1920x1080, and paired with RGB stream timing.
- `context->streams[0]` is read in bandwidth failure logging, which assumes at least one stream in failed contexts.
- Register tables and instance counts must stay aligned with resource caps; mismatches can produce invalid MMIO access or skipped resources.

## Test/Build Signals
- Build coverage comes from compiling the AMD display driver with DCE110 support and all referenced DCE110/DCE shared constructors.
- Resource creation failures log `dm_error()` and often trigger `BREAK_TO_DEBUGGER()`, giving early smoke-test signals for missing registers or allocation errors.
- Functional signals include successful DC initialization, stream validation returning `DC_OK`, correct underlay rejection paths, bandwidth validation logs, and display bring-up on Carrizo/Stoney-class hardware.
