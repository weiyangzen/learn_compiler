# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_chan.c

## Purpose
Creates, initializes, idles, kills, and destroys Nouveau channels used by userspace ABI16, kernel acceleration, fences, and BO migration.

## Important APIs/Data Structures
Exports `nouveau_channel_new`, `nouveau_channel_del`, `nouveau_channel_idle`, `nouveau_channel_kill`, `nouveau_channels_init`, and `nouveau_channels_fini`. `struct nouveau_channel` holds the nvif channel, VMM, push buffer BO/VMA/ctxdma, userd memory/object, VRAM/GART ctxdma objects, fence context, DMA ring cursors, semaphore BO/VMA, blit/software objects, and kill event.

## Control Flow
Channel creation selects a supported host class, allocates and maps a push buffer, creates ctxdma or VMA mappings depending on GPU generation, optionally allocates USERD memory and semaphore memory, constructs the nvif channel, maps USERD, registers kill events, creates legacy VRAM/GART DMA objects, initializes ring pointers and SKIPS padding, creates old software objects when needed, and attaches a fence context. Deletion reverses these allocations and leaves SVM membership if a user object was constructed.

## Dependencies
Depends on nvif class/channel/event APIs, BO allocation/mapping, VMM/VMA helpers, fences, ABI16 constants, SVM, and DMA ring helpers. The module parameter `vram_pushbuf` changes push-buffer placement.

## Integration Points
`nouveau_drm.c` uses channels for graphics and copy-engine acceleration. `nouveau_bo.c` uses the selected move channel. `nouveau_dma.c` provides ring waiting for the `RING_SPACE` macro used by push emission. Fences are created per channel and used by GEM and TTM synchronization.

## Risks
Initialization has many generation-dependent branches; partial failure must unwind through `nouveau_channel_del`. Kill events asynchronously poison fence contexts. Ring bookkeeping is split between `nvif_push` callbacks and `chan->dma`, so mis-accounting can overwrite pending commands. USERD and semaphore allocation behavior changes on Volta/Fermi boundaries.

## Test/Build Signals
Build with all supported channel class macros. Runtime signals include successful kernel channel and CE channel creation, no kill-event warnings, successful fence context creation, and clean idle during suspend/remove.
