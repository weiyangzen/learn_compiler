# Research: sources/linux/drivers/accel/amdxdna/amdxdna_ubuf.h

## Purpose
- Declares the user-buffer import helper that converts VA-table inputs into a dma-buf for AMD XDNA GEM import.

## Important APIs/Data Structures
- Single exported API: `amdxdna_get_ubuf(struct drm_device *dev, u32 num_entries, void __user *va_entries)`.

## Control Flow
- The header only exposes the constructor interface; the implementation handles pinning, dma-buf export, and later SG mapping.

## Dependencies
- Included by `amdxdna_gem.c`.

## Integration Points
- Acts as the boundary between userspace VA-table imports and the generic GEM prime-import path.

## Risks
- The narrow API hides substantial pinning cost and memory-management side effects, so callers must already have validated that a VA-table import is intended.

## Test/Build Signals
- Build signals: successful declaration use from the GEM layer.
- Runtime signals: callers can import VA-table-backed buffers without needing direct knowledge of the pinning implementation.
