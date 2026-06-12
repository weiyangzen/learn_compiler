# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/ltc/base.c

## Purpose
Provides common LTC subdevice lifecycle and public helper operations for compression tag clearing, ZBC table programming, cache invalidate, and cache flush. Generation-specific files supply the hardware callbacks through `struct nvkm_ltc_func`.

## Important APIs/Data Structures
Important APIs are `nvkm_ltc_tags_clear()`, `nvkm_ltc_zbc_color_get()`, `nvkm_ltc_zbc_depth_get()`, `nvkm_ltc_zbc_stencil_get()`, `nvkm_ltc_invalidate()`, `nvkm_ltc_flush()`, and `nvkm_ltc_new_()`. The subdev function table supplies destructor, oneinit, init, and interrupt dispatch.

## Control Flow
Constructor allocates `struct nvkm_ltc`, initializes the subdev and mutex, and computes ZBC index ranges while reserving index 0. Init replays stored ZBC color/depth/stencil entries before calling the backend init. Tag clearing validates bounds, serializes with `ltc->mutex`, then calls backend CBC clear and wait callbacks.

## Dependencies
Depends on `priv.h` and `core/memory.h`. It consumes backend callbacks declared in `ltc/priv.h` and common subdev construction/destruction helpers.

## Integration Points
This file is the stable API used by memory/tag users and graphics setup code. Backends integrate by passing a populated `nvkm_ltc_func` table to `nvkm_ltc_new_()`.

## Risks
`nvkm_ltc_tags_clear()` uses `BUG_ON` for invalid ranges, so callers must validate tag ranges first. Init assumes clear callbacks exist for advertised ZBC ranges; a backend with missing callbacks and nonzero counts would crash.

## Test/Build Signals
Build signals include successful references to `nvkm_ltc_new_()` from every generation file. Runtime signals include correct ZBC replay after init and bounded CBC clear/wait behavior.
