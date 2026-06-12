# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_chan.h

## Purpose
Declares the Nouveau channel structure and lifecycle APIs shared by acceleration, DMA pushbuffer code, BO migration, fences, and SVM.

## Important APIs/Data Structures
`struct nouveau_channel` wraps `struct nvif_chan` and tracks client/VMM ownership, USERD memory/object, runlist/chid/instance/token identity, VRAM/GART/NVSW objects, push buffer BO/VMA/ctxdma/address, fence context, ring counters, USER GET/PUT offsets, semaphore BO/VMA, user/blit objects, kill event, and killed flag. Public functions manage global channel metadata and individual channel creation, deletion, idle, and kill.

## Control Flow
Callers initialize global runlist/channel counts with `nouveau_channels_init`, create channels with `nouveau_channel_new`, wait for completion with `nouveau_channel_idle`, mark failed channels with `nouveau_channel_kill`, and free resources with `nouveau_channel_del`.

## Dependencies
Includes nvif object/event/channel headers and forward-declares `struct nvif_device`. It references Nouveau BO and VMA types through fields without including their definitions in this header.

## Integration Points
Used directly by `nouveau_chan.c`, `nouveau_dma.h/c`, BO copy helpers, `nouveau_bo.c`, `nouveau_dmem.c`, and `nouveau_drm.c` acceleration setup.

## Risks
The public structure exposes low-level ring counters and object handles, so callers can depend on layout details. Correct lifetime requires BO/VMA objects, nvif events, and fence contexts to be torn down in the right order.

## Test/Build Signals
Compile coverage should include all channel users. Runtime signals are channel creation across legacy DMA and GPFIFO classes, fence idle success, and clean teardown after client close or driver remove.
