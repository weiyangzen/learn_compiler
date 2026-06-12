# Research: sources/linux/drivers/gpu/drm/i915/i915_dsb_buffer.c

## Purpose
This file implements the i915 backing-buffer service for display DSB command buffers. It allocates a GEM object, pins it in the GGTT, maps it write-combined for CPU access, and exposes simple read/write/fill/flush/cleanup callbacks through `intel_display_dsb_interface`.

## Important APIs/Data Structures
- Local `struct intel_dsb_buffer` stores `cmd_buf`, pinned `vma`, and requested buffer size.
- `intel_dsb_buffer_create()` allocates and maps the buffer.
- `intel_dsb_buffer_cleanup()` unpins, unmaps, releases, and frees the wrapper.
- `intel_dsb_buffer_ggtt_offset()` returns the GGTT address for hardware programming.
- `intel_dsb_buffer_write()`, `intel_dsb_buffer_read()`, and `intel_dsb_buffer_fill()` operate on dword command storage.
- `intel_dsb_buffer_flush_map()` flushes the object map.
- `i915_display_dsb_interface` exports these callbacks to display code.

## Control Flow
Creation allocates the wrapper, then chooses an object type based on memory topology. On LMEM platforms it creates a contiguous LMEM object; otherwise it creates an internal system-memory object and marks it uncached. The object is pinned into the GGTT, then mapped with `I915_MAP_WC`. On success the wrapper records the VMA, CPU pointer, and size. Any failure drops the object or VMA as needed and returns an error pointer.

## Dependencies
The implementation depends on GEM internal and LMEM object creation, GGTT pinning through `i915_gem_object_ggtt_pin()`, VMA release helpers, cache coherency setup, write-combined object mapping, and the display parent-interface type.

## Integration Points
`i915_driver.c` includes `&i915_display_dsb_interface` in the display parent interface. Display DSB code can allocate command storage without depending on GEM implementation details, then program hardware with the GGTT offset and fill/write commands through the interface.

## Risks
`intel_dsb_buffer_fill()` uses `memset()` with a `u32 val`, so the value is byte-repeated rather than dword-repeated; callers must match that semantic. The bounds check is a warning, not a hard failure. Buffer creation must keep VMA pinning and object mapping lifetimes paired; otherwise DSB hardware may use stale GGTT addresses or CPU writes may not be visible without `flush_map`.

## Test/Build Signals
Build validation requires the display DSB interface type and GEM helpers to match. Runtime signals include successful display DSB buffer creation on both LMEM and non-LMEM platforms, valid GGTT offsets, correct command writes/fills, and clean release during display teardown.
