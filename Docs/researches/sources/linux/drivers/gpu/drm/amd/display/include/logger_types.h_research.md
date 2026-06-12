# Research: sources/linux/drivers/gpu/drm/amd/display/include/logger_types.h

## Purpose
Defines the DAL logger object and category-specific logging macros that route DC messages into DRM or kernel debug logging.

## Important APIs/data structures
`struct dal_logger` stores a `struct drm_device *dev`. `struct dc_log_buffer_ctx` stores a buffer, position, and size for accumulated logs. Category macros cover errors, warnings, DC, surface, HPD, MST, BIOS, bandwidth, sync, backlight, DP caps, events, perf, gamma, DSC, SMU, DP2, IPS, MALL, and register read/write tracing.

## Control flow
There are no functions. Each macro expands directly to `drm_err`, `drm_warn`, `drm_dbg`, `drm_dbg_dp`, `drm_dbg_kms`, `drm_info`, or `pr_debug`.

## Dependencies
Includes `os_types.h` and requires `DC_LOGGER` to resolve to a logger with a DRM device pointer at call sites.

## Integration points
Included by `logger_interface.h` and used broadly by DC subsystems for categorized diagnostics.

## Risks
Logging macros depend on `DC_LOGGER`; missing or invalid logger context can break compilation or dereference invalid devices. Some categories use `pr_debug` instead of DRM device logging, so filtering behavior differs by category.

## Test/build signals
Build signals come from availability of DRM logging APIs and `DC_LOGGER`. Runtime validation is mostly diagnostic: expected log categories should appear under the corresponding DRM dynamic debug or kernel debug controls.
