# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/chan.c

## Purpose
This file implements the generic user-visible display channel object wrapper. It validates channel creation requests, maps per-channel MMIO user regions, controls init/fini ordering, wires event notification, and binds child DMA objects into the display RAMHT when the selected channel type supports pushbuffer submission.

## Important APIs/Data Structures
- `nvkm_disp_chan_new_()` is the shared constructor behind core, per-head channel, and window channel creation.
- `nvkm_disp_chan_object` wraps child DMA objects in an `nvkm_oproxy` so RAMHT entries can be removed when the proxy is destroyed.
- The local `nvkm_object_func nvkm_disp_chan` provides `init`, `fini`, `map`, `ntfy`, `sclass`, and destructor hooks.
- Public constructors are `nvkm_disp_core_new()`, `nvkm_disp_chan_new()`, and `nvkm_disp_wndw_new()`.

## Control Flow
Creation searches `disp->func->user[]` for the requested NVIF class, checks version-zero `nvif_disp_chan_args`, validates the id range and pushbuffer requirement, allocates `struct nvkm_disp_chan`, and optionally calls the channel `push` hook. It then installs the channel in `disp->chan[]` under `disp->client.lock`, rejecting duplicate user channel ids with `-EBUSY`. Init enables channel interrupts before calling the chip-specific `init`; fini calls the chip-specific `fini` and then disables interrupts. Mapping returns a BAR0 IO mapping at the channel-specific user offset. Child object creation delegates to the DMA object class constructor and binds the object through the channel function table.

## Dependencies
The file depends on `chan.h`, `priv.h`, `core/oproxy.h`, `core/ramht.h`, and `nvif/if0014.h`. It relies on the selected chip family to provide `struct nvkm_disp_chan_func` hooks, and on display-engine state such as `disp->uevent`, `disp->ramht`, and `disp->func->user`.

## Integration Points
It is the common bridge between NVIF display channel classes and the chip-specific channel implementations in files such as `nv50.c`, `gf119.c`, `gp102.c`, and `gv100.c`. DMA object child lookup integrates with the device DMAOBJ engine.

## Risks
The pushbuffer boolean check is compact and easy to misread. Channel ids index `disp->chan[]`, so mismatched `ctrl`/`user` values from generation tables can corrupt event routing. Errors after child object construction depend on object teardown to remove partially created proxy state.

## Test/Build Signals
Build coverage comes from all display class constructors that reference this file. Runtime signals include successful channel object creation, BAR0 channel mapping, awaken events through `disp->uevent`, and RAMHT cleanup when DMA-object children are destroyed.
