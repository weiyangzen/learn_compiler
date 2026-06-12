# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/base507c.c

## Purpose
This file implements the original NV50 507c primary base-channel operations and shared base-window infrastructure. It programs primary image state, notifier and semaphore contexts, LUT behavior, atomic acquire metadata, and channel construction.

## Important APIs/Data Structures
- `base507c_update()` emits the base channel update method with core interlock data.
- `base507c_image_set()` and `base507c_image_clr()` program or clear the primary surface.
- `base507c_ntfy_*()` and `base507c_sema_*()` manage notifier and semaphore methods and BO notifier state.
- `base507c_acquire()` and `base507c_release()` validate primary plane state and populate `nv50_head_atom.base`.
- `base507c_format[]`, `base507c`, `base507c_new_()`, and `base507c_new()` define supported formats, function table, and constructors.

## Control Flow
Atomic check calls `base507c_acquire()` to validate no scaling and record base depth/cpp/source geometry. Commit emits notifiers, semaphores, LUT state, image state, and an update through the function table. The constructor creates a DRM primary window, allocates a DMA channel for the display class, and assigns notifier/semaphore offsets.

## Dependencies
The file depends on NVIF display channel creation, push buffer helpers, timer polling, DRM atomic helpers, DRM FourCC formats, nouveau BO notifier macros, and NV507C class method definitions.

## Integration Points
It is the base implementation for NV50 and a common foundation for later base classes. Newer files reuse its acquire/release, notifier, semaphore, image clear, update, and constructor helpers.

## Risks
Surface programming packs pitch and block fields into the same storage method using the caller-prepared image atom, so bad layout preparation can corrupt scanout. Notifier waits poll with a 2-second timeout. FP16 handling applies gain/offset conversion only for a specific format constant.

## Test/Build Signals
Build coverage requires NV507C method macros and DRM format constants. Runtime signals include successful primary-plane atomic checks, visible scanout, working vblank/notifier waits, correct C8/depth handling for color management changes, and no base-channel allocation errors.
