# Research: sources/linux/drivers/gpu/drm/ingenic/ingenic-ipu.c

## Purpose
This file implements the Ingenic JZ47xx IPU as a DRM overlay plane. It programs scaling, colorspace conversion, DMA addresses, and frame restart behavior for JZ4725B and JZ4760-class IPU hardware.

## Important APIs/Data Structures
`struct soc_info` captures per-SoC formats, bicubic capability, manual restart behavior, and coefficient writer. `struct ingenic_ipu_private_state` stores reduced horizontal/vertical scale ratios for atomic commits. `struct ingenic_ipu` embeds a DRM plane plus device/regmap/clock state, cached DMA addresses, sharpness property, and a DRM private object. Important helpers include cubic coefficient generation, JZ4725B/JZ4760 LUT writers, atomic plane update/check/disable callbacks, private-state create/duplicate/destroy, IRQ handler, component bind/unbind, and platform driver probe/remove.

## Control Flow
Probe registers a component. Bind allocates the IPU object, maps MMIO through regmap, gets IRQ and clock, initializes the DRM universal overlay plane, creates the `sharpness` property, prepares the clock, and initializes a private atomic object. Atomic check validates visibility, minimum size, even widths, damage clips, and scale ratios, then forces modesets when OSD/scaling state changes. Atomic update enables the clock, resets/programs hardware on modeset, syncs noncoherent framebuffers, caches new DMA addresses, writes input/output geometry and format, sets YUV CSC, computes resize LUTs, clears status, and starts the IPU. IRQ handling acknowledges frame completion, writes cached addresses for the next frame, optionally restarts manual hardware, and signals DRM vblank. Disable stops and powers down the IPU and disables the backing plane.

## Dependencies
It depends on local Ingenic DRM helpers (`ingenic_drm_plane_config`, `ingenic_drm_plane_disable`, `ingenic_drm_map_noncoherent`), register macros from `ingenic-ipu.h`, DRM atomic/plane/GEM DMA helpers, component framework, regmap, clocks, IRQs, and DT match data.

## Integration Points
The component is bound by the broader Ingenic DRM master. It registers one overlay plane with supported format lists per SoC. It interacts with DRM atomic modesets and vblank, and it uses framebuffer DMA helpers for physical addresses and noncoherent synchronization.

## Risks
Scaling coefficient generation is hardware-specific and ratio reduction must find supported numerators/denominators within a 102% distortion allowance. Packed YUV formats are disabled for JZ4725B due to hardware crash risk. Address updates are split between atomic update and IRQ, so missed interrupts or manual restart mistakes can display stale frames. Clock enable state is tracked manually.

## Test/Build Signals
Build requires Ingenic DRM and the component framework. Runtime signals include successful DT match for `ingenic,jz4725b-ipu` or `ingenic,jz4760-ipu`, overlay plane creation, sharpness property exposure, scaled YUV/RGB display, vblank interrupts, and clean disable/unbind.
