# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/uchan.c

## Purpose
Implements user-facing FIFO channel objects and per-channel engine object proxies. It creates channels from NVIF arguments, maps userd, exposes engine child classes, handles channel events, binds/unbinds engine contexts around object init/fini, and returns channel metadata to clients.

## Important APIs/Data Structures
`struct nvkm_uchan` wraps an NVKM object and `nvkm_chan *`. `struct nvkm_uobj` wraps an `nvkm_oproxy`, channel, channel context, and RAMHT hash. `nvkm_uchan_new()` is the channel constructor. `nvkm_uchan_chan()` returns the internal channel from a user object. The object function table implements dtor/init/fini/map/sclass/uevent. The proxy function table handles engine object context binding and RAMHT cleanup.

## Control Flow
Channel creation validates `union nvif_chan_args`, resolves runlist, optional VMM, DMA context, and userd memory, constructs the wrapper object, then calls `nvkm_chan_new_()` with privacy, device mask, offsets, lengths, and userd parameters. It returns doorbell token, CHID, instance aperture, and instance address to the caller. Channel init binds hardware state if available, allows scheduling, and inserts the channel into the runlist; fini blocks/removes it and unbinds hardware state. Sclass enumeration walks engines on the channel's runlist and wraps engine objects in `nvkm_uobj`. Proxy init increments/initializes engine context references and binds context to the channel; proxy fini decrements and unbinds when no longer used.

## Dependencies
Depends on FIFO private headers, channel/group/chid/runlist internals, GPU object and object-proxy helpers, MMU user memory/VMM lookup, DMA object lookup, and `nvif/if0020.h` channel ABI definitions.

## Integration Points
This is the main bridge between NVIF clients and internal FIFO scheduling. It integrates with nonstall/killed channel events, engine-specific class enumeration, RAMHT object insertion/removal through `nvkm_engn_func`, channel context reference management, runlist insertion/removal, and userd BAR mapping.

## Risks
The proxy context reference paths are subtle: missed refcount transitions can leave engine contexts bound or finalized incorrectly. Errors after object allocation depend on higher-level cleanup. Runqueue filtering for CE engines must match hardware runqueue assignment. Mapping userd assumes the channel function table has a valid `userd` definition and BAR resource.

## Test/Build Signals
Build requires all NVIF, MMU, DMA, channel, and object proxy symbols. Runtime signals include channel creation returning valid token/CHID/instance metadata, mmap of userd working, child engine objects initializing and finalizing cleanly, RAMHT entries removed on destruction, killed/nonstall events delivered, and runlist membership updated on init/fini.
