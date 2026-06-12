# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/base.c

## Purpose
This file implements the shared NVKM display engine base. It manages vblank events, display engine lifecycle, child class exposure, output/head/IOR/connector destruction, and allocation of display engine instances.

## Important APIs/Data Structures
- `nvkm_disp_vblank_func` connects event init/fini to per-head `vblank_get`/`vblank_put`.
- `nvkm_disp_vblank()` notifies vblank listeners for a head.
- `nvkm_disp_class_get()` exposes the root user display class from `disp->func->root`.
- `nvkm_disp` is the `struct nvkm_engine_func` for display engines, with dtor/oneinit/init/fini/intr and base class callbacks.
- `nvkm_disp_new_()` allocates and initializes `struct nvkm_disp`.

## Control Flow
One-time init runs the generation `oneinit` hook, counts heads, and initializes vblank events. Init initializes outputs, runs the generation init hook, then powers each IOR to its normal attached state. Fini calls the generation fini hook and output fini hooks. Interrupt dispatch delegates to `disp->func->intr`. Destruction tears down RAMHT/GPU objects, user events, optional supervisor workqueue, vblank events, connectors, outputs, IORs, heads, and generation-private state.

## Dependencies
The file depends on display private headers for connectors, heads, IORs, and outputs; core client/RAMHT helpers; and NVIF class/event/unpack definitions.

## Integration Points
Generation display files call `nvkm_disp_new_()` with their `nvkm_disp_func`. User-device class enumeration reaches this engine through its base class callback, and vblank notification integrates with event subscribers.

## Risks
Lifecycle ordering matters: outputs are initialized before generation init, IOR power is set after init, and teardown must delete list-owned objects exactly once. Missing generation hooks can be valid, but missing required function pointers such as interrupt or root class support would break runtime behavior.

## Test/Build Signals
Build validates display helper symbols and user class integration. Runtime validation includes display engine creation, vblank event subscribe/unsubscribe, interrupt delegation, suspend/resume fini/init, and clean unload without leaked heads/outputs/connectors.
