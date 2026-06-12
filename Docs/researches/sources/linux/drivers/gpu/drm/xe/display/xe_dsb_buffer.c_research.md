# Research: sources/linux/drivers/gpu/drm/xe/display/xe_dsb_buffer.c

## Purpose
This file implements Xe-backed display state buffer allocation and access callbacks for the Intel display DSB interface.

## Important APIs/data structures
- `struct intel_dsb_buffer` stores a command buffer pointer placeholder, backing `xe_bo`, and buffer size.
- Callback helpers provide GGTT offset lookup, dword read/write, memset fill, create, cleanup, and map flush operations.
- `xe_display_dsb_interface` publishes the callback table.

## Control flow
Creation allocates a small wrapper, then creates a pinned and mapped GGTT-visible BO with WC mapping and VRAM placement on dGPU. Read/write/fill operate directly on the BO vmap. Cleanup unpins/unmaps the BO and frees the wrapper. Flush issues a device write memory barrier and L2 flush for coherency before MMIO consumers read the DSB commands.

## Dependencies
The file depends on DRM's Intel display parent interface, Xe BO allocation, Xe device/tile types, and device cache-flush helpers.

## Integration points
`xe_display.c` installs `xe_display_dsb_interface` into the display parent interface. Shared display DSB code uses it to build command buffers for display register programming.

## Risks
`xe_dsb_buffer_fill()` warns if the requested range exceeds the tracked size but still relies on caller correctness. Coherency depends on both `xe_device_wmb()` and `xe_device_l2_flush()`, especially on discrete GPUs. BO lifetime is owned by the interface cleanup callback.

## Test/build signals
Build signal is linkage of `xe_display_dsb_interface`. Runtime signals include successful DSB command execution, valid GGTT offsets, no WARNs from fill bounds, and no stale DSB data after flush.
