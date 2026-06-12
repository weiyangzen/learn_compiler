# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_kms.c

## Purpose
Initializes and tears down the virtio-gpu device core: feature detection, virtqueue setup, display/capset discovery, KMS initialization, config-change handling, object-free work, and per-file context lifecycle.

## Important APIs/Data Structures
`virtio_gpu_init()` fills `struct virtio_gpu_device`. `virtio_gpu_config_changed_work_func()` handles display hotplug/config events. `virtio_gpu_get_capsets()` populates capset metadata. Driver open/postclose manage `struct virtio_gpu_fpriv`.

## Control Flow
Init requires Virtio 1.0, allocates state, initializes locks/IDAs/workqueues/fence driver/cache, records negotiated features, maps host-visible shared memory if present, finds control/cursor virtqueues, allocates vbuffers, reads scanout/capset counts, initializes modeset, marks the device ready, fetches capsets and display info, and waits for display info completion. Deinit flushes work, resets virtio, and deletes queues. Release frees modeset/vbuffers/cap caches and host-visible `drm_mm`.

## Dependencies
Uses virtio config/ring APIs, DRM managed allocation/printing, DRM file helpers, dma-fence contexts, IDA, waitqueues, workqueues, and internal display/queue/object APIs.

## Integration Points
Called from top-level probe/remove/release in `virtgpu_drv.c`. Provides feature state used by ioctls, debugfs, GEM, PRIME, display, and plane code.

## Risks
Feature-dependent paths must stay consistent with negotiated virtio features. Host-visible memory reservation and `drm_mm` lifetime are shared with VRAM/blob code. Display info waits can time out.

## Test/Build Signals
Runtime logs show negotiated features, scanout count, capset count, and host memory window. Tests should cover KMS-enabled, KMS-disabled, virgl/blob/EDID/capset combinations, config-change hotplug, and open/postclose context destruction.
