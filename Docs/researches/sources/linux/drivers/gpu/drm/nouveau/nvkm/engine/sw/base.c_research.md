# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/sw/base.c

## Purpose
- Implements the common nouveau software engine object/class plumbing and method dispatch from FIFO channels to per-channel software objects.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_sw_mthd`, `nvkm_sw_oclass_new`, `nvkm_sw_oclass_get`, `nvkm_sw_cclass_get`, `nvkm_sw_new_`.
- Important tables/data include `nvkm_sw`.

## Control Flow
- SW engine construction installs class tables and channel constructors; FIFO channel creation calls into the variant-specific channel path.
- Method dispatch flows from `nvkm_sw_mthd()` to a channel object and then to NVSW or vblank semaphore handling depending on the method/subchannel.

## Dependencies
- Includes `priv.h`, `chan.h`, `engine/fifo.h`.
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
