# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/sw/nvsw.c

## Purpose
- Implements the NVSW software object abstraction used by software-engine channels for method handling and user event registration.
- This report is scoped to the listed source file and its directly visible declarations, data, and build entries.

## Important APIs/Data Structures
- Important functions include `nvkm_nvsw_uevent`, `nvkm_nvsw_mthd`, `nvkm_nvsw_new_`, `nvkm_nvsw_new`.
- Important tables/data include `nvkm_nvsw_`, `nvkm_nvsw`.

## Control Flow
- SW engine construction installs class tables and channel constructors; FIFO channel creation calls into the variant-specific channel path.
- Method dispatch flows from `nvkm_sw_mthd()` to a channel object and then to NVSW or vblank semaphore handling depending on the method/subchannel.

## Dependencies
- Includes `nvsw.h`, `chan.h`, `nvif/if0004.h`.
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
