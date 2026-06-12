# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_plane.c

## Purpose
Implements virtio-gpu primary and cursor planes, framebuffer preparation/cleanup, damage-based transfers, scanout/flush commands, imported dma-buf pinning, cursor updates, and drm-panic scanout support.

## Important APIs/Data Structures
Primary planes support `DRM_FORMAT_HOST_XRGB8888`; cursor planes support `DRM_FORMAT_HOST_ARGB8888`. `struct virtio_gpu_plane_state` stores an optional fence. `virtio_gpu_translate_format()` maps DRM formats to virtio formats.

## Control Flow
Atomic check enforces no scaling and marks full damage on framebuffer changes. Prepare_fb creates fences for dumb/imported/blob cases and pins/imports dma-bufs when needed. Primary update merges damage, transfers dumb BO damage to host, updates scanout when framebuffer/source/modeset changes, and flushes the resource. Cursor update transfers new dumb cursor data, then sends update or move cursor command. Cleanup drops fences and unpins imports.

## Dependencies
Uses DRM atomic, damage, GEM plane helpers, panic helpers, virtio DMA buffer support, virtio-gpu object/fence/command APIs, and dma-resv/dma-buf pinning.

## Integration Points
Planes are created by `virtgpu_display.c`. They rely on command helpers from virtqueue code and object import helpers from `virtgpu_prime.c`.

## Risks
Imported object pin/map lifetime spans prepare to cleanup. Flush waits only briefly for primary fenced flushes. Panic paths use atomic allocations and restricted object types. Damage handling assumes uploads are per-buffer.

## Test/Build Signals
Tests should cover page flips with damage clips, full update on FB change, cursor image/move updates, imported dma-buf scanout, blob scanout, and drm-panic scanout buffer retrieval.
