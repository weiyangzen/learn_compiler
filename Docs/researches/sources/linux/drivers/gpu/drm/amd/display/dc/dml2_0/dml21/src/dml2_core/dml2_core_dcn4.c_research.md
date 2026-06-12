# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4.c

## Purpose

This source file implements the DCN4/DCN42 DML2.1 core entry points. It initializes internal mode-library IP and SoC state, runs mode support, builds mode programming, populates informative output, calculates MCache allocation, and contains DCN4-specific handling for implicit SubVP phantom streams and planes.

## Important APIs/data structures

- `core_dcn4_ip_caps_base` and `core_dcn42_ip_caps_base` are generation-specific base `dml2_core_ip_params` tables. They define DPP/OTG/DSC/output counts, buffer sizes, chunk sizes, scaler limits, cursor limits, DSC support, MALL support, flip timing, SubVP delay knobs, and DCN42 MRQ/meta-buffer additions.
- `patch_ip_caps_with_explicit_ip_params()` copies selected internal IP params into public `dml2_ip_capabilities` when an explicit IP bounding box is supplied.
- `patch_ip_params_with_ip_caps()` copies selected public IP capabilities into internal mode-library IP params.
- `core_dcn4_initialize()` and `core_dcn42_initialize()` initialize the core instance from minimum clock table, optional explicit IP bounding box, SoC bounding box, and IP capabilities.
- `create_phantom_stream_from_main_stream()`, `create_phantom_plane_from_main_plane()`, `expand_implict_subvp()`, and `pack_mode_programming_params_with_implicit_subvp()` implement implicit SubVP expansion and packing.
- `core_dcn4_mode_support()` runs the DCN4 mode-support calculation helper and maps selected internal results into public per-plane, per-stream, and global support outputs.
- `core_dcn4_mode_programming()` runs mode-programming calculations and packages global registers, watermarks, per-plane pipe registers, p-state methods, stream programming, MCache allocation, and optional implicit SubVP phantom outputs.
- `core_dcn4_populate_informative()` writes voltage-level selection and asks calculation helpers to fill informative diagnostics.
- `core_dcn4_calculate_mcache_allocation()` asks calculation helpers for non-programming MCache allocation and fixes final X boundaries to match surface width.

## Control flow

Initialization first rejects missing `minimum_clock_table`. It then either copies an explicit IP bounding box and patches public IP caps from it, or copies the generation base caps and patches internal params from public `ip_caps`. In both paths it copies the SoC bounding box and final IP caps into the internal mode library.

For mode support, the code expands implicit SubVP if enabled, builds `mode_support_ex_params`, calls `dml2_core_calcs_mode_support_ex()`, and writes `is_supported`. On success it maps required clocks, p-state support, active and SVP-prefetch bandwidths, per-plane DPP clocks, per-plane support info, per-stream DSC/DTBCLK/ODM info, and stream support info. It derives ODM/DPP counts from the calculation helper's `ODMMode` and `DPPPerSurface` outputs.

For mode programming, the code again expands implicit SubVP, sets calculation parameters including a UCLK DPM index found by exact frequency lookup, and calls `dml2_core_calcs_mode_programming_ex()`. If implicit SubVP is active, a dedicated packer emits main display config plus phantom stream/plane sidecars, FAMS2 state, MALL sizes, MCache ID offsets, and pipe registers. Otherwise, the normal path copies the display config, fills global registers, loops planes and DPP pipe offsets, derives p-state methods from SVP override or vactive/vblank latency, fills MALL size and MCache allocation, populates pipe registers, and emits each stream once using a stream bitmask.

MCache allocation is a small wrapper: clear output, ask the calculation helper for allocation, set the last X boundary for each used plane to the corresponding surface width, mark dedicated MALL MCache as not required, and return success.

## Dependencies

The file includes internal shared/core types, its own public header, DCN4 calculation helper declarations, debug logging, and floating-point math helpers. It directly depends on top-level structures from the listed headers through the internal types: `dml2_display_cfg`, `dml2_ip_capabilities`, `dml2_soc_bb`, `dml2_display_cfg_programming`, DCHUB register sets, MCache allocation, p-state method enums, and display configuration enums.

## Integration points

- `dml2_core_dcn4.h` declares the externally callable functions implemented here.
- `dml_top_soc_parameter_types.h` supplies `dml2_soc_bb` and `dml2_ip_capabilities` inputs used at initialization and UCLK lookup time.
- `dml_top_display_cfg_types.h` supplies all display configuration inputs, including implicit SubVP flags and plane/stream descriptors.
- `dml_top_types.h` supplies programming outputs, MCache allocation, p-state method enums, and mode-support result structures that this file populates.
- `dml_top_dchub_registers.h` supplies global and per-pipe register structures populated through calculation helpers.

## Risks

- `expand_implict_subvp()` appends phantom streams and planes into fixed-size arrays without visible bounds checks in this file. Configurations near `DML2_MAX_PLANES` can overrun if upstream validation is absent.
- Several stream masks use `0x1 << stream_index`; invalid or large stream indices can overflow or skip programming.
- `lookup_uclk_dpm_index_by_freq()` returns index 0 if no exact match is found, which can silently select the wrong DPM latency row.
- The non-implicit path contains `memcpy(&in_out->programming->display_config, in_out->display_cfg, sizeof(struct dml2_display_cfg));`; the source expression is a pointer to a wrapper-like display configuration with metadata in this implementation context, so this deserves scrutiny for type/layout assumptions.
- Initialization mutates `in_out->ip_caps` when explicit IP params are supplied, which may surprise callers that treat initialization inputs as immutable.
- There are suspicious duplicate assignments in the base IP tables and explicit-IP paths, such as repeated `dispclk_delay_subtotal` and assigning `subvp_fw_processing_delay_us` from the allow-width base value.
- Phantom MCache ID offsetting assumes total main cache count is a valid base and that sharing adjustments are sufficient; incorrect counts can cause cache ID collisions.

## Test/build signals

- Build signal: this file should compile with the internal shared type definitions and all `dml2_core_calcs_*` helper declarations available.
- Initialization tests should cover DCN4 and DCN42 with and without explicit IP bounding boxes, verifying copied caps, mutated public caps where expected, and missing minimum-clock-table failure.
- Mode support tests should exercise ODM bypass/combine/split/MSO, DSC, multi-plane shared streams, DRR, implicit SubVP enabled/disabled, and unsupported cases.
- Mode programming tests should verify global registers, per-pipe registers, MCache allocations, p-state method selection, stream de-duplication, and implicit SubVP phantom packing.
- Boundary tests should cover maximum plane/stream counts, no exact UCLK match, zero MCache planes, and configurations that require multiple DPPs per plane.
