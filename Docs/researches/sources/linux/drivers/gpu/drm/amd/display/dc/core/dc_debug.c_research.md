# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_debug.c

## Purpose

`dc_debug.c` contains debug and string-conversion helpers for AMD Display Core. It provides conditional tracing for surface updates and bandwidth clocks, plus human-readable mappings for selected Display Core enums. The file does not program hardware directly; it observes DC state/update structures and emits log messages when the corresponding debug flags are enabled.

## Important APIs and Data Structures

The main debug APIs are:

- `update_surface_trace(struct dc *dc, const struct dc_surface_update *updates, int surface_count)`: logs detailed per-surface update inputs.
- `post_surface_trace(struct dc *dc)`: emits a simple post-surface-processing trace marker.
- `context_clock_trace(struct dc *dc, struct dc_state *context)`: logs current/calculated DCN clock fields from a bandwidth context.
- `dc_status_to_str(enum dc_status status)`: returns a constant string for DC validation/commit status codes.
- `dc_pixel_encoding_to_str(enum dc_pixel_encoding pixel_encoding)`: maps pixel encoding enums to compact labels.
- `dc_color_depth_to_str(enum dc_color_depth color_depth)`: maps color-depth enums to bpc labels.

The most important data structures are `struct dc`, `struct dc_surface_update`, `struct dc_plane_info`, `struct dc_scaling_info`, `struct dc_state`, `context->bw_ctx.bw.dcn.clk`, `enum dc_status`, `enum dc_pixel_encoding`, and `enum dc_color_depth`.

Two local trace macros gate output:

- `SURFACE_TRACE(...)` logs only when `dc->debug.surface_trace` is true.
- `CLOCK_TRACE(...)` logs only when `dc->debug.clock_trace` is true.

Both rely on `DC_LOGGER` resolving to `dc->ctx->logger`.

## Control Flow

`update_surface_trace` iterates over each entry in the supplied `updates` array. For each update it prints the update index, then conditionally prints details for present substructures:

- `flip_addr`: address type, graphics address, metadata address, and immediate-flip flag.
- `plane_info`: color space, pixel format, pitch, surface dimensions/offsets, rotation, stereo format, GFX8 tiling fields, visibility, alpha settings, and GFX9 swizzle.
- `scaling_info`: source, destination, and clipping rectangles plus scaling tap counts.

The function tolerates partial updates by checking each optional pointer before reading it. It does not validate values or mutate the update objects.

`post_surface_trace` only writes a fixed marker if surface tracing is enabled. It is intended to separate later surface-processing phases in the log.

`context_clock_trace` reads clock values from `context->bw_ctx.bw.dcn.clk` and prints two blocks labelled current and calculated. In this file both blocks are populated from the same fields: `dispclk_khz`, `dppclk_khz`, `dcfclk_khz`, `dcfclk_deep_sleep_khz`, `fclk_khz`, and `socclk_khz`.

The enum conversion functions are straightforward switch statements. Known enum values return stable literal strings; unknown or default cases return `"Unexpected status error"` for status, or `"Unknown"` for pixel encoding/color depth.

## Dependencies

The file includes `dm_services.h`, `dc.h`, `core_status.h`, `core_types.h`, and `resource.h`. It depends on Display Core type definitions for update/state structures and enum values, and on DC logging macros such as `DC_LOG_IF_TRACE` and `DC_LOG_BANDWIDTH_CALCS`.

There are no dynamic allocations, reference-count changes, hardware callback calls, or firmware commands in this file. Its only side effect is logging.

## Integration Points

`dc.c` calls `update_surface_trace` when a surface update reaches the configured trace threshold and calls `context_clock_trace` during full plane/stream update commits before or around bandwidth programming. Other DC code can use the string helpers to report validation, pixel encoding, and color depth values in readable form.

The file integrates with `dc->debug` flags rather than with a separate debug subsystem. If `surface_trace` or `clock_trace` is disabled, the trace functions effectively become no-op wrappers apart from local loop/control overhead.

## Risks

The trace functions assume valid `dc`, `dc->ctx`, and `dc->ctx->logger` state. They also assume that any non-null nested update pointers refer to valid structures. A caller that passes stale or partially initialized pointers could cause invalid reads during logging.

`update_surface_trace` logs low-level address and tiling information. That is useful for debugging flips and bandwidth issues, but it can produce verbose logs and expose physical/address-like values in debug output.

The clock trace labels say "Current" and "Calculated", but both currently print the same `context->bw_ctx.bw.dcn.clk` fields. Consumers should treat it as a snapshot of context clock data, not as an automatic comparison between two separate clock sources.

The enum string helpers must be kept aligned with enum definitions. If new `enum dc_status`, `enum dc_pixel_encoding`, or `enum dc_color_depth` values are added elsewhere without updating this file, logs will fall back to generic unknown/unexpected text.

## Test and Build Signals

Build coverage should confirm that all enum cases referenced here still exist and that the logging macros are available through the included headers. Since this file has no standalone tests, practical validation is through successful DC builds and runtime logs.

Runtime signals are visible only when debug flags are enabled: surface-update traces should appear for flips, plane-info changes, scaling changes, and post-surface markers; clock traces should show the DCN clock fields for committed contexts. The string helpers can be validated indirectly by checking user-facing or debug logs for expected status, pixel encoding, and color-depth names instead of fallback `"Unknown"` or `"Unexpected status error"` values.
