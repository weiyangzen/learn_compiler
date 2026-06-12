# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/core_status.h

## Purpose
`core_status.h` defines display-core status codes and string conversion helpers. It centralizes success and failure reasons used by validation, resource allocation, bandwidth checks, link training, DSC, cursor support, and other DC operations.

## Important APIs/data structures
`enum dc_status` starts with `DC_OK = 1` and assigns positive values to specific validation/resource failures. Codes cover missing controller, stream encoder, clock source, link encoder, and DSC resources; controller/encoder/surface/bandwidth/scaling/DSC validation failures; DP link bandwidth/training/payload failures; unsupported pixel formats or values; clock limit failures; DP tunnel bandwidth validation; hardware cursor support failure; and `DC_ERROR_UNEXPECTED = -1`.

The header declares `dc_status_to_str`, `dc_pixel_encoding_to_str`, and `dc_color_depth_to_str`.

## Control flow
Validation and commit-preparation paths return `enum dc_status`. Callers compare against `DC_OK` for success and use the string helpers to log user-readable diagnostics. Pixel encoding and color depth string helpers support related logging or trace output.

## Dependencies
The header includes `dc_hw_types.h` for `enum dc_pixel_encoding` and `enum dc_color_depth`.

## Integration points
`resource_funcs` in `core_types.h` returns `enum dc_status` from validation and state mutation routines. `hw_sequencer.h` also uses `enum dc_status` for hardware-application and clock-programming callbacks.

## Risks
`DC_OK` is positive rather than zero, and unexpected failure is negative while most failures are positive. Callers must avoid generic zero-is-success assumptions. String conversion functions must stay synchronized with enum additions to avoid misleading logs.

## Test/build signals
Build signals include successful compilation of all functions returning `enum dc_status`. Tests should verify that validation errors propagate without being collapsed, and logging should show meaningful strings for each status used by resource and link paths.
