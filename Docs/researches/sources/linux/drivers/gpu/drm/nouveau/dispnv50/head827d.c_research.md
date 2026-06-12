# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/head827d.c

## Purpose
`head827d.c` adapts the baseline head programming to NV827D-era hardware, mainly adding explicit cursor and LUT context DMA programming while reusing most NV507D behavior.

## Important APIs/data structures
The file defines private NV827D cursor, core, and output LUT setters and publishes `const struct nv50_head_func head827d`. It reuses `head507d_view()`, `head507d_mode()`, `head507d_olut()`, `head507d_core_calc()`, `head507d_core_clr()`, cursor layout/format helpers, base/overlay bounds, dither, and procamp.

## Control flow
The callback flow mirrors `head507d`: wait for push-buffer space, emit generation-specific methods, and return immediately on wait failure. Cursor and LUT clear paths also clear their context DMA handles. Core set writes offset, size, storage, params, context DMA, and viewport point using NV827D method names.

## Dependencies
It depends on `head.h`, `core.h`, NVIF push helpers, and `cl827d` register definitions. It uses the shared core channel from `nv50_disp()`.

## Integration points
Selected by the display core function table for matching hardware. It interoperates with `head.c` state masks and `lut.c` double-buffered LUT memory through `asyh->olut.handle` and `asyh->olut.offset`.

## Risks
Because most callbacks are inherited, the boundary between NV507D-compatible and NV827D-specific method semantics must remain accurate. Missing context DMA clears can leave stale cursor or LUT references.

## Test/build signals
Build validates NV827D method fields. Runtime signals include cursor and LUT enable/disable without stale DMA references, plus inherited baseline mode, scaler, procamp, and dither behavior.
