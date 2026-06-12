# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_drv.c

## Purpose
Registers the virtio-gpu DRM driver on the virtio bus, handles probe/remove/shutdown/config-changed entry points, exposes module parameters/features, and declares the DRM driver.

## Important APIs/Data Structures
`virtio_gpu_driver` is the virtio bus driver with feature table and callbacks. `driver` is the DRM driver with modeset/GEM/render/atomic/syncobj/cursor features, GEM PRIME import hooks, ioctls, dumb create, debugfs, and release hook. `virtio_gpu_modeset` controls modeset enablement.

## Control Flow
Probe checks firmware-driver and modeset policy, allocates a DRM device using the parent DMA-capable device, handles PCI/VGA aperture quirks, sets max DMA segment size, initializes virtio-gpu core, registers DRM, and starts DRM clients. Remove unplugs DRM, shuts down atomic state, deinits, and drops the device. Module init temporarily arbitrates legacy VGA resources before registering the virtio driver.

## Dependencies
Uses virtio core, PCI/VGA aperture handling, DRM core/client/fbdev helpers, module params, and internal virtio-gpu initialization/ioctl/GEM APIs.

## Integration Points
Top-level entry for all virtio-gpu functionality. Config changes schedule work in `virtgpu_kms.c`. The DRM driver hooks connect to `virtgpu_kms.c`, `virtgpu_gem.c`, `virtgpu_ioctl.c`, and `virtgpu_prime.c`.

## Risks
Using the parent device for DRM is necessary for DMA APIs; changing that can break mappings. Modeset can be disabled by module param or firmware-driver policy. VGA arbitration applies only to virtio-vga PCI devices.

## Test/Build Signals
Runtime signals include virtio device probe logs, DRM registration, feature negotiation, client setup, and clean unplug/remove behavior. Build requires virtio and DRM symbols.
