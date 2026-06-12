# Research: sources/linux/drivers/gpu/drm/vkms/vkms_crtc.c

## Purpose
Implements VKMS CRTC state management, vblank timer handling, atomic helper hooks, composer scheduling, CRC source hooks, color management setup, and CRTC allocation.

## Important APIs/Data Structures
Uses `struct vkms_output` as the CRTC container and `struct vkms_crtc_state` as the driver-specific CRTC state. Public API is `vkms_crtc_init`. DRM funcs include reset/duplicate/destroy state, vblank timer funcs, and CRC source hooks. Helper funcs include atomic check/begin/flush/enable/disable and vblank timeout handling.

## Control Flow
Vblank timeout handles DRM vblank accounting under `output->lock`, snapshots the composer state, updates pending frame range under `composer_lock`, marks CRC pending, and queues composer work. Atomic duplicate/reset initialize composer work. Atomic check adds affected planes, counts visible planes, allocates the active plane array, and stores visible `vkms_plane_state` pointers. Atomic begin locks `output->lock` across commit publication; flush handles vblank events, publishes the current composer state, and unlocks. Initialization allocates a managed CRTC with planes, installs helper funcs, sets gamma size/color management/background color, initializes locks, and creates an ordered composer workqueue.

## Dependencies
Depends on DRM atomic helpers, blend/vblank/probe helpers, dma-fence signalling, managed DRM allocation, and composer functions declared in `vkms_drv.h`.

## Integration Points
The CRTC links plane state preparation to the composer worker and CRC subsystem. `vkms_drv.c` flushes old composer work during atomic commit tail. `vkms_composer.c` consumes active planes and pending frame/writeback state.

## Risks
Work lifetime is sensitive: destroy warns if composer work is still pending. Active plane arrays are allocated once per new CRTC state and freed on destroy. Lock ordering between atomic commit, vblank timer, and composer state publication must prevent workers from reading partially updated state. Vblank event arming must handle `drm_crtc_vblank_get` failure by sending immediately.

## Test/Build Signals
No build or runtime test was run. Runtime signals include stable CRC generation, no pending-work warnings on state destroy, and correct vblank/event behavior under atomic commits.
