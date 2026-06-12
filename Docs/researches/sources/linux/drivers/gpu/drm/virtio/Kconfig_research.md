# Research: sources/linux/drivers/gpu/drm/virtio/Kconfig

## Purpose
Defines configuration options for the virtio-gpu DRM driver and optional modesetting support.

## Important APIs/Data Structures
`DRM_VIRTIO_GPU` is a tristate depending on DRM, VIRTIO_MENU, and MMU. It selects virtio, DRM client selection, KMS helper, GEM shmem helper, and virtio DMA shared buffer support. `DRM_VIRTIO_GPU_KMS` is a bool default-y option controlling scanout/modeset support.

## Control Flow
Kconfig enables the driver for virtual GPU devices and optionally includes KMS behavior. If KMS is disabled, runtime init masks modeset/atomic features.

## Dependencies
Requires DRM, virtio, MMU, shmem GEM helpers, and virtio shared DMA buffer infrastructure.

## Integration Points
Controls the virtio-gpu Makefile. The KMS symbol is checked by `virtgpu_kms.c` during device initialization.

## Risks
Headless use can disable KMS, which changes driver feature bits. Missing selected helpers would break core GEM, KMS, or dma-buf paths.

## Test/Build Signals
Build signals include successful `virtio-gpu.ko` linkage. Runtime signals include virtio GPU probe with or without scanouts depending on `DRM_VIRTIO_GPU_KMS`.
