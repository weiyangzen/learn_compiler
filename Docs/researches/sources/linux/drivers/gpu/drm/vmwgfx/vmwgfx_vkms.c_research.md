# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_vkms.c

## Purpose
This file implements vmwgfx's optional virtual KMS vblank and CRC support. It simulates vblank interrupts with an hrtimer, provides DRM vblank callbacks, generates pipe CRCs from the active scanout surface, and coordinates VKMS state with non-atomic vmwgfx modeset work.

## Important APIs/data structures
The exported API includes device lifecycle hooks `vmw_vkms_init()` and `vmw_vkms_cleanup()`, per-CRTC init/cleanup and atomic hooks, vblank enable/disable/timestamp callbacks, CRC source callbacks, CRC surface assignment, and lock helpers. `enum vmw_vkms_lock_state` models an atomic lock state: unlocked, modeset-owned, or vblank-owned. The per-display-unit `vkms` fields include hrtimer, period, CRC work item, CRC state spinlock, active surface, frame range, and CRC enabled/pending flags.

## Control flow
Initialization reads `guestinfo.vmwgfx.vkms_enable`, initializes DRM vblank if enabled, and allocates an ordered CRC workqueue. Enabling vblank computes timestamp constants, sets up an hrtimer, and starts periodic callbacks. The timer advances by one frame period, calls `drm_crtc_handle_vblank()`, and, if CRC is enabled and a surface is present, queues CRC work for the current frame range. The worker references the surface, synchronizes GPU work, maps the backup BO, computes `crc32_le()` row by row, and submits CRC entries for missed frames. Atomic begin/flush lock and unlock the VKMS state around modesets.

## Dependencies
It depends on DRM CRTC, vblank, debugfs CRC, vmwgfx BO/resource/KMS/surface-cache helpers, hrtimer/workqueue APIs, CRC32, delays, and host guestinfo access.

## Integration points
`vmwgfx_stdu.c` wires these callbacks into CRTC funcs and atomic helpers and supplies the active display surface for CRC. DRM tests can use the `"auto"` CRC source exposed by this file.

## Risks
The atomic lock is implemented with busy-waiting `atomic_cmpxchg()` because modesets include non-atomic operations. Timeout behavior needs monitoring under long modesets. CRC generation assumes a mappable synchronized surface backing BO. The worker can fall behind vblank and intentionally emits repeated CRCs over a frame range.

## Test/build signals
Build signals include vmwgfx with DRM vblank and CRC support. Runtime tests should enable guestinfo VKMS, verify vblank counts/timestamps, modeset while vblank runs, enable/disable CRC source, compare stable CRCs for unchanged surfaces, and ensure cleanup cancels timers/work.
