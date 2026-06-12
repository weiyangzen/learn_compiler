# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/wndw.c

## Purpose
`wndw.c` implements the common DRM plane/window layer for NV50 display. It handles framebuffer pinning, context DMA creation, atomic plane validation, image/scale/blend/LUT/CSC state derivation, notifier/semaphore flushing, generic window construction, format-modifier validation, and DRM panic scanout support.

## Important APIs/data structures
Exported APIs are `nv50_wndw_new_`, `nv50_wndw_new`, `nv50_wndw_flush_set`, `nv50_wndw_flush_clr`, `nv50_wndw_ntfy_enable`, `nv50_wndw_wait_armed`, and `const struct drm_plane_funcs nv50_wndw`. Important internal structures include `struct nv50_wndw`, `struct nv50_wndw_atom`, `struct nv50_wndw_ctxdma`, `struct nv50_wndw_func`, and `struct nv50_wimm_func`.

## Control flow
Atomic check finds new/old head atom state, handles visibility, recalculates LUT/CSC state, validates framebuffer format and plane scaling, derives image layout/format/present mode, computes blend/point state, calls generation-specific acquire/release callbacks, and marks clear/set masks for modesets or disables. Prepare FB pins the BO in VRAM, creates/reuses a context DMA handle when needed, records offsets, and lets generation-specific prepare code adjust state. Commit flushing clears old sema/notifier/LUT/CSC/image state, programs new image/LUT/CSC/scale/blend/point state, updates interlocks, and uses WIMM/OIMM for point-only updates.

## Dependencies
It depends on `wndw.h`, `wimm.h`, `handles.h`, NVIF object/class/DMA APIs, NVHW class macros, DRM atomic/fourcc/framebuffer/GEM/panic helpers, TTM BO mapping, Nouveau GEM/BO helpers, and `tile.h`.

## Integration points
`head.c` creates primary/overlay/cursor plane objects and consumes head/window masks set here. `disp.c` calls flush and notifier wait helpers during atomic commit. Legacy overlay/base/cursor and generic window generation files implement `nv50_wndw_func` callbacks used by this common code.

## Risks
The code contains many hardware-sensitive invariants: C8 scanout needs an input LUT or stolen output LUT, LUT changes disable async flips, context DMA handles differ on Blackwell, point-only WIMM updates must interlock with normal window updates, and modifier validation varies by chipset. Error paths after pinning or GEM prepare can leave resources pinned if future changes add failures after pin without matching cleanup.

## Test/build signals
Signals include successful plane creation, framebuffer pin/unpin balance, supported format/modifier acceptance, atomic plane updates without notifier timeouts, correct async flip behavior, working zpos/alpha/blend properties, and visible DRM panic output on tiled and linear scanout buffers.
