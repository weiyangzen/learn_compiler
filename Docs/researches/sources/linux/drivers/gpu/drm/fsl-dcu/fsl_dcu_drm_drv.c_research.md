# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_drv.c

## Purpose
This file is the platform DRM driver for the Freescale/NXP DCU display controller. It allocates the driver-private `fsl_dcu_drm_device`, maps DCU registers through regmap, registers the derived pixel clock, initializes optional TCON support, allocates/registers the DRM device, and manages IRQ, vblank, suspend/resume, and teardown.

## Important APIs/Data Structures
Key entry points are `fsl_dcu_drm_probe()`, `fsl_dcu_drm_remove()`, `fsl_dcu_drm_shutdown()`, `fsl_dcu_load()`, `fsl_dcu_unload()`, and the PM callbacks. `fsl_dcu_regmap_config` describes 32-bit MMIO registers with `DCU_INT_STATUS` and `DCU_UPDATE_MODE` marked volatile. `fsl_dcu_drm_driver` advertises GEM, modeset, and atomic support using DRM DMA GEM and fbdev helpers. `fsl_dcu_soc_data` instances encode layer counts and register layout for `fsl,ls1021a-dcu` and `fsl,vf610-dcu`.

## Control Flow
Probe matches OF data, maps the register resource, gets the IRQ and clocks, enables the DCU clock, registers a divider pixel clock, initializes TCON, allocates the DRM device, stores private data, and registers DRM. DRM registration calls the driver's load hook, which initializes KMS, enables LS1021A pixel clock gating via syscon when present, initializes vblank, installs the interrupt handler, and validates the legacy fb depth. IRQ handling reads `DCU_INT_STATUS`, reports vblank to DRM for CRTC 0, and writes the status back to clear bits. Suspend disables IRQs, suspends mode config, and disables the DCU clock; resume reverses that, re-enables TCON bypass, clears plane registers, and resumes DRM mode config.

## Dependencies
The driver depends on platform device and device tree infrastructure, clocks, syscon/regmap, DRM core, DRM atomic helpers, DRM GEM DMA helpers, fbdev DMA helper setup, vblank, and `fsl_tcon`.

## Integration Points
`fsl_dcu_drm_modeset_init()` in the KMS file builds CRTCs, encoder, and outputs. `fsl_dcu_drm_init_planes()` is called on resume to reset layer registers. The OF match table binds the driver to SoC-specific layer geometry, while `drm_client_setup_with_color_mode()` creates the legacy client framebuffer.

## Risks
`syscon_regmap_lookup_by_compatible()` is only checked against `-ENODEV`; other errors still enter the update path. The TCON object is initialized but remove does not call `fsl_tcon_free()`, so any clock ownership assumptions should be checked against devm lifetime expectations. Error unwinding after `fsl_tcon_init()` also unregisters clocks but does not explicitly free TCON resources. The IRQ reset masks all interrupts and only vblank is handled, so new interrupt users need mask/unmask changes.

## Test/Build Signals
Build coverage comes from `CONFIG_DRM_FSL_DCU` and related DRM helper dependencies. Runtime smoke signals are successful platform probe, `drm_dev_register()`, vblank delivery without IRQ storms, fbdev client creation at 16/24/32 bpp, suspend/resume with clock and IRQ recovery, and correct operation on both LS1021A and VF610 compatible strings.
