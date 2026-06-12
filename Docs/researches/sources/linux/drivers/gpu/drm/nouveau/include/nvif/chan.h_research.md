# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/chan.h

## Purpose
Declares the NVIF channel object, channel function hooks, DMA/GPFIFO construction helpers, wait/push/post helpers, and event construction entry points.

## Important APIs/Data Structures
- Structs: `nvif_chan`, `nvif_chan_func`, `nvif_map`, `nvif_push`, `nvif_user`.
- Functions/prototypes: `u32`, `void`, `int`, `nvif_chan_dma_wait`, `nvif_chan_gpfifo_wait`, `nvif_chan_gpfifo_push`, `nvif_chan_gpfifo_post`, `nvif_chan506f_gpfifo_push`, `nvif_chan506f_gpfifo_kick`, `nvif_chan906f_read_get`, `nvif_chan906f_gpfifo_read_get`, `nvif_chan906f_gpfifo_post`.

## Control Flow
Callers construct the wrapper object through `u32`, `void`, invoke the declared helpers for object-specific operations, and tear it down through the matching destructor where present. The embedded `nvif_object` or parent pointer carries calls into the common NVIF object/ioctl path.

## Dependencies
- Direct includes: `push.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with the common `nvif_object` hierarchy and the NVIF driver operations table.
- Public declarations present: structs `nvif_chan`, `nvif_chan_func`, `nvif_map`, `nvif_push`, `nvif_user`; functions `u32`, `void`, `int`, `nvif_chan_dma_wait`, `nvif_chan_gpfifo_wait`, `nvif_chan_gpfifo_push`, `nvif_chan_gpfifo_post`, `nvif_chan506f_gpfifo_push` and 4 more.

## Risks
The wrapper structs embed common NVIF object state and often expose lifecycle pairs. Missing destructor calls, mismatched map/unmap handling, or stale prototype assumptions can leak object handles or leave MMIO mappings active.

## Test/Build Signals
- Build signal: protected by an include guard.
- validated by compiling the implementation files that include this declaration and by runtime paths that exercise the declared contract.
