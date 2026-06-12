# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/wndwc37e.c

## Purpose
- Implements the C37E display window method backend for Nouveau's NV50 display path.
- Programs window image, input LUT, CSC, blend, notifier, semaphore, and update methods through an `nvif_push` command stream.
- Provides the shared `wndwc37e_new_()` constructor used directly by C37E and reused by later window classes.

## Important APIs/Data Structures
- `wndwc37e_image_set()` and `wndwc37e_image_clr()` bind or clear the ISO image surface, size, storage, format, source rectangle, and output rectangle.
- `wndwc37e_ilut()`, `wndwc37e_ilut_set()`, and `wndwc37e_ilut_clr()` prepare and program the C37E input LUT controls.
- `wndwc37e_csc_set()` writes the 12-entry CSC matrix; `wndwc37e_csc_clr()` is a no-op for this generation.
- `wndwc37e_blend_set()`, `wndwc37e_ntfy_set()`, `wndwc37e_sema_set()`, and `wndwc37e_update()` program composition, notifiers, semaphores, and interlocked update submission.
- `wndwc37e_format[]` advertises accepted DRM formats, and `struct nv50_wndw_func wndwc37e` wires callbacks into the display-plane framework.

## Control Flow
- Atomic plane validation enters through `wndwc37e_acquire()`, which delegates scaling limits to `drm_atomic_helper_check_plane_state()`.
- Commit preparation populates `struct nv50_wndw_atom`; the set/clear helpers translate that state into NVC37E method words after `PUSH_WAIT()` capacity checks.
- `wndwc37e_update()` writes core/cursor/window interlock flags, emits `UPDATE`, and kicks the push buffer.
- Construction calls `nv50_wndw_new_()` for plane setup and `nv50_dmac_create()` for the DMA channel, then assigns notifier and semaphore offsets.

## Dependencies
- Depends on `wndw.h`, `atom.h`, DRM atomic helper APIs, Nouveau BO/display infrastructure, `nvif` push helpers, and `nvhw/class/clc37e.h` method definitions.
- Uses kernel bit helpers and DRM format/modifier constants through included Nouveau and DRM headers.

## Integration Points
- Used as the base implementation for C37E-class windows and as a compatibility layer for later files that reuse its acquire/release, notifier, semaphore, blend, update, image clear, and constructor logic.
- Integrates with the NV50 display interlock model via `NV50_DISP_INTERLOCK_WNDW` and per-window `BIT(index)` data.

## Risks
- Method word packing is hardware-sensitive; wrong shifts such as LUT/image offsets divided by 256 or notifier offsets divided by 16 can misaddress GPU memory.
- `PUSH_WAIT()` counts must cover the following method writes or pushes can overflow.
- The constructor assigns `*pwndw` before returning errors, so callers must follow the surrounding Nouveau ownership conventions.
- CSC clear being a no-op relies on later state programming or hardware defaults.

## Test/Build Signals
- Build success validates the NVC37E macro names and `nv50_wndw_func` callback signatures.
- Runtime signals are atomic plane checks, successful DMAC channel allocation, visible plane scanout, notifier wakeups, semaphore behavior, and absence of push-buffer errors.
