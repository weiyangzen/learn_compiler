# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_dma.h

## Purpose
Defines push-buffer ring helper macros, object handle constants, and the `nouveau_dma_wait` interface for Nouveau channel command emission.

## Important APIs/Data Structures
Public macros include `NOUVEAU_DMA_SKIPS`, `NV50_DMA_PUSH_MAX_LENGTH`, `NV50_DMA_IB_MAX`, object handles such as `NvDmaFB`, `NvDmaTT`, `NvNotify0`, and `NvSema`, plus inline helpers `RING_SPACE`, `OUT_RING`, `WRITE_PUT`, `FIRE_RING`, and `WIND_RING`. It also defines software object method offsets used by legacy page flips/fences.

## Control Flow
Command emitters reserve space with `RING_SPACE`, write dwords with `OUT_RING`, flush current PUT with `FIRE_RING`, or rewind local cursor state with `WIND_RING`. `WRITE_PUT` includes a memory barrier and a push-buffer read before writing USER PUT to order CPU writes against GPU fetch.

## Dependencies
Includes `nouveau_bo.h` and `nouveau_chan.h`, and relies on BO mapped read/write helpers plus nvif USERD writes.

## Integration Points
Used by channel setup, BO copy implementations, dmem migration, and older display/fence paths that emit raw push commands. The constants are part of the ABI16 channel object model.

## Risks
These helpers manipulate low-level channel state without locking; callers must hold the relevant channel/client serialization. The SKIPS and PUT ordering assumptions are hardware-workaround sensitive.

## Test/Build Signals
Build signal is successful inclusion wherever push helpers are used. Runtime validation comes from stable command submission, no ring timeouts, and correct legacy fence/page-flip behavior.
