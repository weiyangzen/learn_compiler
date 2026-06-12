# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_encoder.h

## Purpose
`nouveau_encoder.h` defines Nouveau display encoder state, especially for DP/HDMI/MST outputs, and declares encoder/DisplayPort helper entry points used by the modesetting code.

## Important APIs/Data Structures
`struct nouveau_encoder` embeds `struct nouveau_i2c_encoder`, DCB output data, an `nvif_outp`, output-resource index, connector and I2C links, current programmed CRTC/mode/control state, audio state protected by `nouveau_drm.audio.lock`, DP capabilities/rates/link-training state, MST topology state, and callback hooks for save/restore/update. `struct nv50_mstm` wraps `drm_dp_mst_topology_mgr` and tracks MST availability, suspension, link count, and modified/disabled flags. Helpers convert between DRM and Nouveau encoder types.

## Control Flow
The header is declarative. Consumer code uses `nouveau_encoder()` to recover Nouveau state from a `drm_encoder`, then calls DP/MST helpers such as detect, train, power-down, IRQ service, and mode validation. The `update` callback programs an output for a head/protocol/depth combination.

## Dependencies
It depends on NVIF output interfaces, DCB BIOS output descriptions, DRM DP and MST helpers, the NV04 I2C encoder wrapper, and local display connector/head types.

## Integration Points
Display code uses this structure to bridge DRM encoder/connector objects to Nouveau output hardware. DP helpers integrate with hotplug IRQ work, link training, MST topology management, and atomic state connector lookup.

## Risks
The structure mixes cached software state and hardware-programmed state; `crtc` explicitly tracks actual hardware, not proposed DRM state. DP MST fields require `hpd_irq_lock` for state accessed outside reprobe paths. Audio state has a separate lock and can race if consumers bypass it.

## Test/Build Signals
Build signals are successful compilation with DRM DP/MST helpers and dispnv04 I2C support. Runtime signals include stable DP detect/training, MST add/remove/service behavior, and correct mode validation for NV50 DP.
