# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/sw/chan.h

## Purpose
- Declares the private software channel object, event bit definitions, channel callbacks, and constructor/method entry points.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_sw_chan_ctor`, `nvkm_sw_chan_mthd`.
- Important local types include `struct nvkm_sw_chan`, `struct nvkm_sw_chan_func`.

## Control Flow
- This header has no standalone runtime flow; it shapes compilation by declaring state, callback tables, and helper prototypes used by companion C files.
- Control passes through whichever implementation installs the declared callbacks or includes the declared data.

## Dependencies
- Includes `core/object.h`, `core/event.h`, `priv.h`.
- Relies on NVKM object/event/FIFO infrastructure and NVIF class/event ABI definitions.

## Integration Points
- Used by FIFO channel object creation so user-visible NVIF software classes can receive methods and events.
- Variant files provide per-chip `nvkm_sw_func` tables consumed by the common SW base constructor.

## Risks
- Software method routing depends on subchannel and method numbers; accepting an unexpected method can mis-signal user events or semaphores.
- Channel teardown must unregister events and release GPU objects before FIFO resources disappear.

## Test/Build Signals
- Build signals are SW engine object linkage plus NVIF class constants resolving for each variant.
- Runtime signals include channel object creation, software method dispatch, vblank semaphore/event delivery, and clean channel teardown.
