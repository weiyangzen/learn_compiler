# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/dce_calcs.c

## Purpose

`dce_calcs.c` implements AMD Display Core bandwidth calculations for DCE-era ASICs. The file is explicitly described as a hardware-engineering spreadsheet translation, so its job is to preserve hardware-validated formulas rather than present idiomatic kernel structure. It maps an ASIC revision and active display pipe set into bandwidth, clock, latency, watermark, stutter, blackout, and link-capability outputs used for display programming and configuration validation.

## Important APIs and Data Structures

- `bw_calcs_version_from_asic_id()` maps `struct hw_asic_id` family/revision values to `enum bw_calcs_version` entries such as Carrizo, Stoney, Polaris variants, VegaM, and Vega10.
- `bw_calcs_init()` fills caller-provided `struct bw_calcs_dceip` and `struct bw_calcs_vbios` tables with hard-coded platform parameters for the detected bandwidth-calculation version. These structures carry IP limits, DRAM characteristics, clock states, latencies, buffer sizes, scaler efficiencies, display pipe counts, compression knobs, and feature support flags.
- `bw_calcs()` is the public evaluation entry point. It consumes `struct dc_context`, DCE IP/VBIOS tables, an array of `struct pipe_ctx`, and writes `struct dce_bw_output`.
- `calculate_bandwidth()` is the large private formula engine. It consumes `bw_calcs_dceip`, `bw_calcs_vbios`, and mutable `struct bw_calcs_data`; it computes surface enables, request sizes, buffer allocations, urgent/stutter/DRAM-switch watermarks, required clocks, low-power state permissions, and link bit-per-pixel estimates.
- `populate_initial_data()` translates active `pipe_ctx` state into `bw_calcs_data` inputs: timing totals, pixel rate, viewport size, scaling taps/ratios, rotation, bytes per pixel, stereo/interlace defaults, and underlay/graphics surface placement.
- `is_display_configuration_supported()` performs the final high-voltage DISPCLK and SCLK ceiling check against `dce_bw_output`.
- `all_displays_in_sync()` checks whether active OPP-head streams are timing-synchronizable when multi-monitor mclk switching is configured.

## Control Flow

Initialization begins in `bw_calcs_init()`: the ASIC family/revision is converted to a `bw_calcs_version`, temporary DCE IP and VBIOS structures are allocated, then a switch fills version-specific constants. Recognized versions include Carrizo, Polaris10, VegaM, Polaris11, Polaris12, Stoney, and Vega10; unrecognized versions fall through the default path after allocation.

Runtime evaluation starts in `bw_calcs()`. It allocates `struct bw_calcs_data`, calls `populate_initial_data()`, optionally computes display synchronization status, and if at least one display exists, invokes `calculate_bandwidth()` for the active clock table. The result is copied into `dce_bw_output` as clock rates, power-state enables, blackout recovery time, and A watermark marks.

For non-Carrizo paths, `bw_calcs()` mutates the `vbios` clock fields through casts to recompute B and C watermark marks under alternate low/mid clock assumptions. It then performs a final recomputation for D marks, using Carrizo-specific all-high behavior or non-Carrizo mid-clock substitutions, and restores the original clock fields before return. With no displays, it emits permissive state-change flags and zero clocks.

Inside `calculate_bandwidth()`, the flow is a long staged pipeline: allocate temporary YCLK/SCLK/surface arrays; classify underlay and graphics surfaces; set enables and pixel formats; validate pipe, scaler, line buffer, FBC, rotation, and mode constraints; derive chunking, tiling, scatter-gather, request sizes, page close/open costs, burst times, line transfer times, required SCLK/DISPCLK, state-change permissions, stutter efficiency, latency support, and output BPP limits. Temporary arrays are freed on exit paths.

## Dependencies

The file includes `resource.h`, `dm_services.h`, `dce_calcs.h`, `dc.h`, `core_types.h`, `dal_asic_id.h`, and `calcs_logger.h`. It depends on AMD display core structures (`dc_context`, `pipe_ctx`, streams, planes, scaler data, timing data), ASIC revision macros, fixed-point bandwidth helpers from the bandwidth-calculation layer, kernel allocation/free helpers via `dm_services.h`, and resource synchronization/type helpers used by `all_displays_in_sync()`.

## Integration Points

The primary integration point is `bw_calcs()`, which display validation/programming code can call with the current pipe topology to determine if the configuration is supportable and to obtain watermarks and clocks. `bw_calcs_init()` integrates with hardware discovery by turning `hw_asic_id` data into versioned bandwidth tables. Debug integration appears through `ctx->dc->debug.bandwidth_calcs_trace`, which triggers printing of DCE IP, VBIOS, and initial data before calculation.

Watermark output arrays map internal surface indices to `dce_bw_output` watermark slots, with special handling for systems with `ctx->dc->caps.max_slave_planes`. The function also updates `calcs_output->all_displays_in_sync`, making resource timing synchronization part of the power-state decision path.

## Risks

- The core formula block is large and intentionally non-idiomatic. Small mechanical cleanups can alter hardware-validated behavior and are risky unless backed by display bandwidth validation.
- `bw_calcs()` temporarily casts away `const` on `vbios` to alter clock fields for alternate watermark passes. The code restores values, but this pattern is fragile if new early returns or shared callers are introduced.
- `calculate_bandwidth()` uses many fixed-size surface slots and hard-coded surface index conventions. Misaligned index changes can corrupt watermark selection or underlay/graphics handling.
- Allocation failure in `calculate_bandwidth()` returns without explicit status, leaving callers to continue using whatever data was already present in `bw_calcs_data`.
- Pixel-format and rotation handling defaults can silently classify unknown formats as 4 bytes per pixel or leave rotation defaults unchanged.
- The final support check only compares output DISPCLK/SCLK to high-voltage maxima; correctness still depends on the earlier formula pipeline having set all constraint-derived outputs consistently.

## Test and Build Signals

Build coverage should come from AMDGPU Display Core compilation with this file and its included headers. Useful runtime signals include successful mode validation across Carrizo, Stoney, Polaris, VegaM, and Vega10 variants; watermark programming that matches hardware expectations; debug traces from `bandwidth_calcs_trace`; and regression tests or hardware runs covering underlay, 4:2:0 formats, FBC, rotation, multi-display, display writeback, blackout, and multi-monitor mclk switching paths.
