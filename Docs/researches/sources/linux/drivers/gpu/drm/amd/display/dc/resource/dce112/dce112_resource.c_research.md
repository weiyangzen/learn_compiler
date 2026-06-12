# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.c

## Purpose
`dce112_resource.c` implements the resource pool for DCE 11.2 Polaris-class display hardware. It adapts the DCE110 pattern to DCE11.2 register maps, Polaris resource caps, combo PHY PLL clock mapping, and a stricter one-plane validation model.

## Important APIs and Data Structures
- Public constructor: `dce112_create_resource_pool(num_virtual_links, dc)`.
- Exported helpers: `dce112_validate_bandwidth()` and `dce112_add_stream_to_ctx()` are declared in the header and reused by DCE120.
- `resource_map_phy_clock_resources()` maps DP and virtual streams to the DP DTO and non-DP streams to the PLL tied to the link transmitter.
- `find_matching_pll()` maps UNIPHY A-F to `DCE112_CLK_SRC_PLL0` through `DCE112_CLK_SRC_PLL5`.
- `dce112_res_pool_funcs` installs DCE112 destroy, link encoder, panel control, bandwidth, plane validation, stream addition, global validation, and DCE110 stream-encoder matching callbacks.
- `polaris_10_resource_cap` and `polaris_11_resource_cap` select hardware counts based on ASIC revision.

## Control Flow
Creation allocates a `dce110_resource_pool` wrapper, then `dce112_resource_construct()` assigns BIOS register tables, picks Polaris caps, sets DC caps, creates six combo PHY PLL clock sources plus a DP DTO clock source, creates DMCU/ABM/IRQ service, creates each pipe block, creates AUX and I2C engines, calls generic `resource_construct()`, fills plane caps, constructs the DCE112 HW sequencer, initializes DCE bandwidth state, and imports PPLIB clock and watermark range data.

Stream addition maps pool resources, calls `resource_map_phy_clock_resources()` for clock assignment, then builds pipe hardware parameters with the DCE110 helper and info frames. Global validation rejects more than one plane per stream and rejects video-format planes. Destruction frees pipe objects, DDC engines, stream encoders, clock sources, audio, ABM, DMCU, and IRQ service.

## Dependencies
Dependencies include DCE11.2 register headers, DCE110 base resource helpers, DCE100 plane validation, DCE112 HW sequencer, DCE shared block constructors, DCE110 IRQ service, PPLIB clock and watermark APIs, and bandwidth calculation helpers.

## Integration Points
- Used as a resource factory for DCE11.2 ASICs.
- Supplies `dce112_validate_bandwidth()` and `dce112_add_stream_to_ctx()` to DCE120 through the DCE120 resource callback table.
- Shares DCE110 pool layout and stream encoder matching.
- Updates PPLIB/SMU watermark ranges through `dm_pp_notify_wm_clock_changes()`.

## Risks
- `resource_map_phy_clock_resources()` depends on `stream->link->link_enc->transmitter`; missing or unexpected link encoder data returns no clock source.
- Clock and memory-level fallback logic has several table-index assumptions and must handle both old and latency-aware PPLIB APIs.
- Plane validation is intentionally restrictive, so enabling overlays or video planes would require coordinated changes in global validation and bandwidth paths.
- Resource caps must match the static register arrays for all pipe, DDC, stream encoder, and PLL instances.

## Test/Build Signals
- Build signals include successful compilation with DCE11.2 register headers and shared DCE100/DCE110 helpers.
- Runtime smoke signals are successful Polaris resource-pool creation, no `dm_error()` during block allocation, correct PLL selection by transmitter, successful bandwidth validation, and expected rejection of unsupported multi-plane/video-surface configurations.
