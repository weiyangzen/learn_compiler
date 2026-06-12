# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/ipuv3-plane.h

## Purpose
`ipuv3-plane.h` declares the IPUv3 plane wrapper and the plane APIs shared between core, CRTC, and plane implementation files.

## Important APIs/Data Structures
`struct ipu_plane` embeds `struct drm_plane` and stores IPU handles: `struct ipu_soc *ipu`, `struct ipuv3_channel *ipu_ch`, optional `alpha_ch`, `struct dmfc_channel *dmfc`, `struct ipu_dp *dp`, DMA channel number, DP flow id, and a `disabling` flag. Declared APIs include `ipu_plane_init()`, `ipu_plane_mode_set()`, `ipu_plane_irq()`, `ipu_plane_disable()`, `ipu_plane_disable_deferred()`, and `ipu_plane_atomic_update_pending()`.

## Control Flow
The header has no executable flow. It defines how plane implementation state is exposed to `ipuv3-crtc.c`: CRTC code can request the plane EOF IRQ, disable planes during CRTC shutdown, complete deferred disables after commits, and query whether an update is still pending.

## Dependencies
It forward-declares DRM and IPUv3 types and is included by `imx-drm-core.c`, `ipuv3-crtc.c`, and `ipuv3-plane.c`. The declared `ipu_plane_mode_set()` is not implemented in the listed source file, so either it is legacy/dead declaration or implemented outside the subset in other project versions.

## Integration Points
The CRTC's `plane[2]` array stores pointers to this type. `ipu_plane_init()` binds DRM plane state to IPU hardware channels; `ipu_plane_disable_deferred()` is called by the core atomic commit tail after flip completion.

## Risks
The public struct exposes hardware handles directly, so callers can bypass plane implementation invariants if expanded carelessly. The `disabling` flag coordinates across atomic disable and commit-tail paths; incorrect use can leave channels enabled or disable them too early.

## Test/Build Signals
Compile-time signals include agreement on the `struct ipu_plane` layout. Runtime signals are indirect: CRTC bind should create primary and optional overlay `ipu_plane` instances, EOF IRQ lookup should succeed, and deferred disable should clear the `disabling` flag after hardware shutdown.
