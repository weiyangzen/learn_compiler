# Research: sources/linux/drivers/gpu/drm/xe/display/xe_tdf.c

## Purpose
This file implements the shared Intel display `intel_td_flush()` hook for Xe.

## Important APIs/data structures
- `intel_td_flush(struct intel_display *display)` converts the display object to `xe_device` and calls `xe_mmio_td_flush()`.

## Control flow
The function is a direct adapter: display to DRM device, DRM device to Xe device, then Xe MMIO TLB/data flush.

## Dependencies
It depends on shared Intel display core/TDF declarations and Xe device/MMIO helpers.

## Integration points
Shared display code can invoke `intel_td_flush()` during operations that need display translation/data flush semantics while Xe performs the actual MMIO flush.

## Risks
The helper assumes the display object's DRM pointer maps to a valid Xe device. If future platforms need tile-specific flushing, the current device-level call may need more context.

## Test/build signals
Build coverage is any display code requiring `intel_td_flush()`. Runtime signals are absence of stale display translations or data after operations that call the flush hook.
