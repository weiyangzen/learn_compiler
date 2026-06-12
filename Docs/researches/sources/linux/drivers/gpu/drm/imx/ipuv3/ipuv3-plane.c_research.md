# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/ipuv3-plane.c

## Purpose
`ipuv3-plane.c` implements IPUv3 DRM planes, including format/modifier support, resource acquisition, atomic validation, IDMAC/DMFC/DP programming, separate alpha channels, PRG/PRE assignment, and deferred disable behavior.

## Important APIs/Data Structures
`struct ipu_plane_state` extends `drm_plane_state` with `use_pre`. `struct ipu_plane` is declared in `ipuv3-plane.h` and stores IPU resource handles. The file defines all-format and RGB-only format tables, linear and PRE modifier lists, plane funcs/helpers, and public functions `ipu_plane_irq()`, `ipu_plane_disable()`, `ipu_plane_disable_deferred()`, `ipu_plane_atomic_update_pending()`, `ipu_planes_assign_pre()`, and `ipu_plane_init()`.

## Control Flow
Plane init chooses format lists based on DP flow, exposes PRE modifiers when PRG is present, initializes zpos/color properties, and acquires IDMAC, optional alpha IDMAC, DMFC, and optional DP resources. Atomic check validates no scaling, positioning only for overlays, minimum size, EBA/UBO/VBO alignment and ranges, pitch limits, chroma subsampling offsets, separate-alpha constraints, and forces CRTC modesets when active size/format/pitch/planar offsets change. Atomic update programs DP window/global alpha, optionally configures PRG/PRE and substitutes internal SRAM EBA, updates color-space conversion, performs fast buffer flips when no modeset is needed, otherwise programs DMFC, CPMEM, bursts, planar offsets, separate alpha channel, double buffers, and enables the plane. Disable marks the plane for deferred disable and may disable DP channel immediately.

## Dependencies
The file depends on DRM atomic/GEM DMA helpers, DRM color properties, IPUv3 IDMAC/DMFC/DP/PRG/PRE APIs, and local CRTC/core code for deferred commit sequencing. It assumes DMA-backed framebuffers.

## Integration Points
`ipuv3-crtc.c` uses `ipu_plane_irq()`, `ipu_plane_disable()`, and `ipu_plane_atomic_update_pending()`. `imx-drm-core.c` calls `ipu_planes_assign_pre()` after generic atomic checks. The PRE assignment logic coordinates available PRG channels globally across all planes and makes tiled modifiers fatal if PRE cannot be assigned.

## Risks
Hardware alignment requirements are strict: EBA, UBO, VBO, alpha EBA, and pitches must remain valid. Fast flip skips most reprogramming and is unsafe if modeset-relevant state changes are not detected during check. The `alpha_eba` variable is initialized to zero and only set in full reprogram paths; separate-alpha fast flips depend on old configuration and should be tested carefully. PRE assignment mutates framebuffer modifier to linear when no modifier was present, which relies on DRM core tolerance.

## Test/Build Signals
Build requires IPUv3 PRG/PRE and IDMAC APIs. Runtime tests should cover primary and overlay planes, DP background/foreground alpha behavior, planar YUV and NV12/NV16 offsets, separate alpha formats, tiled/supertiled modifiers with PRE, fast page flips without modesets, active format/size changes that force modesets, and IDMAC timeout logging during disable.
