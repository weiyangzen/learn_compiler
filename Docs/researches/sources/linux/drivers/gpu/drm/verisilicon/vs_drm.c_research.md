# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_drm.c

## Purpose
Creates and manages the DRM device for the Verisilicon DC platform driver, including GEM DMA helpers, mode config, CRTC/bridge construction, registration, fbdev client setup, shutdown, and IRQ dispatch.

## Important APIs/Data Structures
`vs_drm_driver` declares modeset/GEM/atomic support with DMA GEM and fbdev helpers. `vs_gem_dumb_create()` enforces 128-byte pitch alignment. `vs_drm_initialize()`, `vs_drm_finalize()`, `vs_drm_shutdown_handler()`, and `vs_drm_handle_irq()` are the main internal APIs.

## Control Flow
Initialization allocates `struct vs_drm_dev`, initializes mode config, removes conflicting framebuffers, creates CRTC/bridge pairs for each display, initializes vblank, configures mode limits, starts polling, resets mode config, registers DRM, and starts clients. Finalize unregisters, stops polling, shuts down atomic state, and clears the DC backpointer.

## Dependencies
Uses DRM driver, atomic, GEM DMA, fbdev DMA, framebuffer, OF/probe helpers, vblank, aperture removal, and internal CRTC/bridge/DC headers.

## Integration Points
Called from `vs_dc_probe()` after hardware setup. IRQs from `vs_dc_irq_handler()` enter `vs_drm_handle_irq()`, which maps vsync bits to `drm_crtc_handle_vblank()`.

## Risks
CRTC array indexes must match display ids. IRQ handling warns only once for unknown bits, so persistent hardware status bugs can be hidden. Dumb pitch alignment is a hardware contract.

## Test/Build Signals
Build requires selected DRM helpers. Runtime signals include `/dev/dri` registration, fbdev setup, vblank operation, successful atomic modesets, and clean shutdown/unregister.
