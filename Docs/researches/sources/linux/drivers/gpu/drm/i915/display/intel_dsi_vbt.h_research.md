# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dsi_vbt.h

## Purpose
`intel_dsi_vbt.h` exposes the VBT-driven DSI initialization and sequence execution interface.

## Important APIs/data structures
The header forward-declares `enum mipi_seq` and `struct intel_dsi`. It declares `intel_dsi_vbt_init()`, `intel_dsi_vbt_gpio_init()`, `intel_dsi_vbt_exec_sequence()`, and `intel_dsi_log_params()`.

## Control flow
DSI probe calls `intel_dsi_vbt_init()` after connector VBT data is available. Platform setup can call `intel_dsi_vbt_gpio_init()` with current panel state. Panel power/backlight paths call `intel_dsi_vbt_exec_sequence()` for specific `enum mipi_seq` values. Diagnostics call `intel_dsi_log_params()`.

## Dependencies
The header includes Linux types only. The sequence enum is defined in `intel_dsi_vbt_defs.h`, allowing users that already know the enum to include the lightweight API separately.

## Integration points
This API connects VBT parsing data in connector panel structures with DSI encoder setup and panel sequencing code.

## Risks
The initializer returns bool, so callers must abort or fall back on false. Sequence execution assumes initialized `intel_dsi` hosts and connector sequence pointers.

## Test/build signals
Build coverage catches prototype drift. Runtime validation includes successful DSI probe, expected logged parameters, and correct panel sequencing through all required MIPI sequence IDs.
