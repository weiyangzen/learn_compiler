# Research: sources/linux/drivers/gpu/drm/i915/gvt/display_helpers.h

## Purpose
`display_helpers.h` adapts GVT display code to the i915 display-device helper API for MMIO base and register offset calculations.

## Important APIs and Data Structures
The header defines `DISPLAY_MMIO_BASE()`, `INTEL_DISPLAY_DEVICE_PIPE_OFFSET()`, `INTEL_DISPLAY_DEVICE_TRANS_OFFSET()`, `INTEL_DISPLAY_DEVICE_CURSOR_OFFSET()`, and `gvt_for_each_pipe()`. There are no local structures.

## Control Flow
There is no executable flow. `gvt_for_each_pipe()` expands to a loop from `PIPE_A` to `I915_MAX_PIPES` and filters through `intel_display_device_pipe_valid()`.

## Dependencies
The header includes `display/intel_gvt_api.h` and depends on display-device helper functions. A comment notes a current cast workaround where some `TRANSCONF()` call sites pass transcoders to pipe-based addressing.

## Integration Points
`display.c` uses these macros to iterate valid pipes and compute register addresses. The helpers isolate GVT code from direct display-device API calls.

## Risks
The `TRANSCONF()` workaround preserves existing behavior but may be wrong for `TRANSCODER_EDP`; future display register API changes could require revisiting these aliases. Invalid pipe filtering depends on display-device metadata being initialized.

## Test and Build Signals
Build failures would show mismatches with display helper APIs. Runtime signals are correct pipe iteration and register access on platforms with varying pipe counts.
