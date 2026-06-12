# Research: sources/linux/drivers/gpu/drm/amd/display/dc/basics/calcs_logger.h

## Purpose

`calcs_logger.h` is a static helper header for emitting detailed bandwidth-calculation diagnostics from the AMD display core. It does not compute bandwidth values; it serializes the current contents of calculation inputs and intermediate/result structures into `DC_LOG_BANDWIDTH_CALCS()` messages.

The file is intended for inclusion by bandwidth calculation code that already has the relevant structure definitions in scope. Its logging output covers DCE IP capability data, VBIOS-derived timing and memory data, and the large `bw_calcs_data` working set used by the display bandwidth model.

## Important APIs/Data Structures

- `DC_LOGGER` is defined as `ctx->logger`, wiring the display-core logging macros to the `struct dc_context` passed into each helper.
- `print_bw_calcs_dceip(struct dc_context *ctx, const struct bw_calcs_dceip *dceip)` logs IP capability fields such as cursor limits, DMIF sizes, scaler efficiencies, request limits, chunk widths, and throughput factors.
- `print_bw_calcs_vbios(struct dc_context *ctx, const struct bw_calcs_vbios *vbios)` logs memory topology, clock levels, latency values, PHY/DISP clock limits, scatter-gather enablement, cursor width, compression rate, and blackout timing.
- `print_bw_calcs_data(struct dc_context *ctx, struct bw_calcs_data *data)` logs the bandwidth solver's active data set, including scalar fields, per-surface arrays, multi-dimensional timing arrays, and urgent-latency SCLK arrays.
- The logged structures are not declared in this file. They are expected to come from the bandwidth-calculation headers included before this helper is used.
- Fixed-point fields use `bw_fixed_to_int()` for display, so the report output is integer-rounded/logging-oriented rather than full-precision dumps.

## Control Flow

Each function is linear logging code. The `dceip` and `vbios` helpers print a banner and then one log line per field. `print_bw_calcs_data()` first logs scalar fields, then iterates over `maximum_number_of_surfaces` to print per-surface booleans, enums, integers, and fixed-point values. It then walks `line_source_transfer_time` and `dram_speed_change_line_source_transfer_time` with nested `maximum_number_of_surfaces x 3 x 8` loops, walks several `3 x 8` margin/burst/clock arrays, and finally logs six urgent-latency SCLK entries.

There are no branches beyond loop bounds. The functions assume valid pointers and correctly sized arrays matching the constants used by the bandwidth model.

## Dependencies

- Requires `struct dc_context` with a `logger` member compatible with `DC_LOG_BANDWIDTH_CALCS()`.
- Requires the bandwidth-calculation structures `bw_calcs_dceip`, `bw_calcs_vbios`, and `bw_calcs_data`.
- Requires the logging macro `DC_LOG_BANDWIDTH_CALCS()`.
- Requires `bw_fixed_to_int()` and the `bw_fixed` type used by the logged structures.
- Requires constants such as `maximum_number_of_surfaces`.

## Integration Points

The helper is an instrumentation surface for bandwidth calculation code. Callers can include it where the full bandwidth model types are visible and invoke the static functions to dump the model state around calculations, validation failures, or debugging sessions.

The output is coupled to field names in the bandwidth data structures. When those structures evolve, this file must be updated if complete debug dumps are expected. Because the functions are `static` in a header, every translation unit that includes this file gets private copies.

## Risks

- The helpers trust all pointers; a null `ctx`, null logged structure, or invalid `ctx->logger` will fail at runtime.
- The log format uses `%d` for many unsigned fields and fixed-point integer conversions, which is suitable for existing diagnostics but can obscure signedness or precision.
- `print_bw_calcs_vbios()` logs `memory_type` twice, likely accidental duplication.
- Array traversal is hard-coded to model dimensions. Any mismatch between structure array sizes and `maximum_number_of_surfaces`, `3`, `8`, or `6` would create out-of-bounds risk.
- Since this is a header with non-inline `static` functions, inclusion in many files can increase object size, though the scope remains internal.

## Test/Build Signals

There are no standalone tests in this file. Build coverage comes from any translation unit that includes the header and has the required bandwidth types/macros in scope. Useful validation signals are successful AMD display driver compilation and log inspection from bandwidth-calculation debug paths. Changes should be checked with compiler format warnings enabled because this file is mostly format-string-to-field wiring.
