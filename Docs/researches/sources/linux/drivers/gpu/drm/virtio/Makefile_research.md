# Research: sources/linux/drivers/gpu/drm/virtio/Makefile

## Purpose
Defines the object list for the virtio-gpu DRM module.

## Important APIs/Data Structures
`virtio-gpu-y` includes driver, KMS, GEM, VRAM, display, virtqueue, fence, object, debugfs, plane, ioctl, PRIME, trace point, and submit objects.

## Control Flow
Kbuild links the listed objects into `virtio-gpu.o` when `CONFIG_DRM_VIRTIO_GPU` is enabled.

## Dependencies
The file references objects beyond this work subset, notably `virtgpu_vram.o` and `virtgpu_vq.o`, which provide declarations used by the listed headers and implementations.

## Integration Points
This is the module-level integration point joining virtio bus probe, DRM, KMS, GEM, command queue, synchronization, and dma-buf functionality.

## Risks
Object list omissions produce unresolved symbols or missing runtime behavior. Trace point objects must stay linked when trace declarations are used.

## Test/Build Signals
The primary signal is successful build/link of `virtio-gpu.ko` or built-in object under `CONFIG_DRM_VIRTIO_GPU`.
