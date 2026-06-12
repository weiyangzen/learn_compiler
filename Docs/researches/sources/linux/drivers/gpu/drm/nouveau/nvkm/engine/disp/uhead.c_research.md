# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/disp/uhead.c

## Purpose
Implements the user object for a display head, mainly for vblank event subscription and scanout position queries. It connects an NVIF head ID to internal `nvkm_head` state and head function callbacks.

## Important APIs and Data Structures
Key APIs are `nvkm_uhead_new`, `nvkm_uhead_mthd`, `nvkm_uhead_mthd_scanoutpos`, `nvkm_uhead_uevent`, and `nvkm_uhead_dtor`. Important structures include `struct nvkm_head`, `struct nvkm_disp`, `struct nvkm_object`, `struct nvkm_uevent`, `union nvif_head_args`, `union nvif_head_scanoutpos_args`, and the `nvkm_head->arm` timing state.

## Control Flow
Creation validates ABI version 0, finds the requested head through `nvkm_head_find`, and installs a single object per head under `disp->client.lock`. The scanout method refreshes head state through `head->func->state`, copies vertical and horizontal totals/blanking bounds into NVIF output, rejects unsupported zero timing values with `-ENOTSUPP`, timestamps before and after `head->func->rgpos`, and returns the current raster position. Event setup subscribes to `head->disp->vblank` for `NVKM_DISP_HEAD_EVENT_VBLANK`.

## Dependencies
Dependencies are `head.h`, core event helpers, `if0013` head ABI, and NVIF event constants. It assumes generation-specific head functions provide `state` and `rgpos` callbacks when scanout position is supported.

## Integration Points
The root display object in `udisp.c` exposes this constructor as `NVIF_CLASS_HEAD`. DRM/KMS code can use the head object to subscribe to vblank and query scanout position for page-flip timing. It integrates with display interrupt setup in files such as `tu102.c`, which enable per-head vblank status paths.

## Risks
Pre-NV50 VGA timing can lack total values, deliberately triggering the DRM timestamping fallback. The code trusts the head function table once the head exists, so missing callbacks would be a generation integration bug. Like other display user objects, only one user object per head is allowed at a time.

## Test and Build Signals
Build signals are successful compilation against head ABI and event helpers. Runtime signals are delivered vblank events, nonzero scanout timing on supported heads, and correct `-ENOTSUPP` fallback behavior on legacy VGA heads.
