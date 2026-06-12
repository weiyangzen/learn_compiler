# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_dma.c

## Purpose
Implements ring-space waiting for legacy Nouveau DMA push buffers, including GET pointer polling, wraparound, and lockup timeout handling.

## Important APIs/Data Structures
Exports `nouveau_dma_wait`. Internal `READ_GET` reads `chan->user_get` from USERD, validates it against the push buffer address range, tracks progress with a previous GET pointer and timeout counter, and returns an adjusted dword index.

## Control Flow
`nouveau_dma_wait` loops until `chan->dma.free` can satisfy the requested size. It ignores invalid GET values and GET values in the SKIPS area, computes free space for behind/ahead fetch positions, emits a jump back to the start when the end lacks space, waits for GET to leave the skipped area, writes PUT to restart at `NOUVEAU_DMA_SKIPS`, and updates `cur/put/free`.

## Dependencies
Depends on Nouveau channel/BO/DMA headers, VMM include context, nvif USERD reads, `udelay`, and the ring output macros in `nouveau_dma.h`.

## Integration Points
`RING_SPACE` in `nouveau_dma.h` calls this before command emission by old push paths. Channel `nvif_push.wait` callbacks bridge this logic to newer `PUSH_*` helper usage.

## Risks
Timeout tuning and GET validation are hardware-sensitive. Incorrect wrap handling can cause command overwrite or false idle detection. The code intentionally avoids writing PUT equal to GET in the SKIPS area to avoid a documented fetch race.

## Test/Build Signals
Runtime validation comes from command submission on pre-GPFIFO paths, ring wraparound under heavy push traffic, and no `-EBUSY` timeouts during BO moves or page flips.
