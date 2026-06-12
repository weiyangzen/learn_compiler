# Research: sources/linux/drivers/gpu/drm/i915/display/intel_gvt_api.c

## Purpose
Exports a small namespaced API for GVT consumers to query display MMIO layout information and pipe validity without directly depending on internal display macros.

## Important APIs/Data Structures
- `intel_display_device_pipe_offset()` wraps `INTEL_DISPLAY_DEVICE_PIPE_OFFSET()`.
- `intel_display_device_trans_offset()` wraps `INTEL_DISPLAY_DEVICE_TRANS_OFFSET()`.
- `intel_display_device_cursor_offset()` wraps `INTEL_DISPLAY_DEVICE_CURSOR_OFFSET()`.
- `intel_display_device_mmio_base()` wraps `DISPLAY_MMIO_BASE()`.
- `intel_display_device_pipe_valid()` validates pipe range and runtime pipe mask.
- All functions are exported with namespace `"I915_GVT"`.

## Control Flow
Each wrapper directly returns a macro-derived value. Pipe validation first rejects out-of-range enum values, then checks `DISPLAY_RUNTIME_INFO(display)->pipe_mask`.

## Dependencies
Uses Linux types, display core/register definitions, runtime display info, and export-symbol support.

## Integration Points
Provides a narrow bridge from i915 display internals to GVT code that needs MMIO offsets for pipe/transcoder/cursor emulation or validation.

## Risks
The wrappers expose internal layout assumptions as exported symbols, so macro changes must preserve GVT expectations. Pipe validity depends on runtime info being initialized before callers query it.

## Test/Build Signals
Build coverage requires namespace export support and GVT consumers importing `"I915_GVT"`. Runtime validation is correct offsets and valid-pipe filtering in virtualized display paths.
