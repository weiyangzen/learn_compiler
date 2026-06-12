# Research: sources/linux/drivers/gpu/drm/xe/display/xe_initial_plane.c

## Purpose
This file implements Xe support for taking over firmware-programmed initial display planes during driver load.

## Important APIs/data structures
- `xe_initial_plane_vblank_wait()` waits for an early vblank by polling `PIPE_FRMTMSTMP`.
- `initial_plane_bo()` creates a pinned BO representing the existing framebuffer memory.
- `xe_alloc_initial_plane_obj()` initializes an Intel framebuffer around that BO.
- `xe_initial_plane_setup()` pins the inherited framebuffer into GGTT and records the VMA.
- `xe_display_initial_plane_interface` publishes the callbacks.

## Control flow
Early vblank wait reads the pipe timestamp and waits for it to change. Initial BO creation rejects empty configs, aligns the inherited base/size to VRAM page size, validates dGPU GGTT PTE direct-memory state, maps physical VRAM or stolen memory, and creates a pinned mapped BO. Allocation builds a DRM mode command from the inherited framebuffer and initializes the Intel framebuffer. Setup pins the framebuffer and stores the GGTT surface address in the plane state.

## Dependencies
The file depends on Intel display plane/framebuffer types, display register definitions, fbdev stolen-memory policy, Xe BO and GGTT helpers, Xe MMIO polling, stolen TTM manager support, and VRAM metadata.

## Integration points
The interface is installed by `xe_display.c` and used by shared display probe code to preserve boot splash or firmware framebuffer contents during modeset takeover.

## Risks
Inherited plane programming can point at invalid or inaccessible memory; dGPU paths check the DM bit and usable VRAM size. Stolen-memory takeover is skipped if the initial FB is too large relative to stolen memory and fbcon is enabled. Early vblank wait has no IRQ and relies on polling with a timeout.

## Test/build signals
Build signals are linkage of `xe_display_initial_plane_interface`. Runtime signals include preserved boot framebuffer, valid GGTT surface addresses, no invalid initial-plane range errors, and graceful fallback when initial-plane BO creation fails.
