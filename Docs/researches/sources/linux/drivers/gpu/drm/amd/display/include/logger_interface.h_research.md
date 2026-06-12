# Research: sources/linux/drivers/gpu/drm/amd/display/include/logger_interface.h

## Purpose
Defines higher-level display logging and tracing convenience macros for surface updates, clock context, connectivity events, display test logs, performance tracing, and unimplemented code markers.

## Important APIs/data structures
Declares `update_surface_trace`, `post_surface_trace`, and `context_clock_trace`. Macros include `DAL_LOGGER_NOT_IMPL`, `DC_ERROR`, `DC_SYNC_INFO`, connectivity event macros, DTN log wrappers, performance trace start/end, display stats wrappers, and `LOG_GAMMA_WRITE`.

## Control flow
Most macros expand into logging calls and sometimes suppress unused parameter warnings. `DAL_LOGGER_NOT_IMPL` uses a static boolean to print a warning once per macro site. Performance tracing records a timestamp and logs elapsed ticks only when debug tracing is enabled.

## Dependencies
Includes `logger_types.h` and expects symbols such as `dc_ctx`, `dc`, `log_ctx`, DRM logging functions, and DM timestamp/log helpers to exist in macro use sites.

## Integration points
Used throughout DC for error, sync, link training, mode-set, event detection, performance, and gamma traces. It wraps category macros from `logger_types.h`.

## Risks
Macro APIs rely on local variable names, which can cause surprising compile errors outside expected call contexts. `LOG_GAMMA_WRITE` is empty in this header, so gamma trace calls can compile away.

## Test/build signals
Build failures usually indicate macro use outside its required local context. Runtime signals include expected DRM debug categories, one-time not-implemented warnings, and performance trace output only when enabled.
