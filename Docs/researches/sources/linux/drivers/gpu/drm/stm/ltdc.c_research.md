# Research: sources/linux/drivers/gpu/drm/stm/ltdc.c

## Purpose
`ltdc.c` drives the STM32 LTDC display controller for the STM DRM driver. It creates DRM CRTCs and planes, programs display timings, frame buffers, pixel formats, blending, YCbCr conversion, CRC capture, interrupts, clocks, reset, and hardware capability discovery.

## Important APIs/Data Structures
The public lifecycle functions are `ltdc_load()`, `ltdc_unload()`, `ltdc_suspend()`, and `ltdc_resume()`. The file uses `struct ltdc_device` and `struct ltdc_caps` from `ltdc.h`, plus extensive register and bitfield definitions. Important static tables include hardware-version pixel-format maps, DRM format lists, layer register layouts, YCbCr conversion coefficients, and `stm32_ltdc_regmap_cfg`. DRM callbacks are grouped into CRTC, plane, and encoder function tables.

## Control Flow
`ltdc_load()` gets endpoints, clocks, optional bus/LVDS clocks, bridges/panels, reset, MMIO, regmap, hardware caps, interrupts, CRTC, planes, and vblank support, then disables clocks and enables runtime PM. `ltdc_get_caps()` reads hardware ID/layer count/bus width and selects feature flags by version. CRTC mode setting converts DRM timings into LTDC sync, back porch, active, and total registers, handles bus polarity and optional YCbCr output, and sets the line interrupt. Plane update writes window coordinates, pixel format, alpha/blending, DMA addresses, pitch, line count, optional YUV planes and coefficients, layer enable, and shadow reload. IRQ handling services vblank/CRC and counts FIFO or transfer errors.

## Dependencies
The file depends on DRM atomic, bridge, panel, GEM DMA framebuffer helpers, regmap MMIO, clocks, resets, pinctrl, platform resources, runtime PM, and OF graph discovery.

## Integration Points
`drv.c` allocates `struct ltdc_device` and calls into this file. Bridges or panels from device tree are attached to LTDC encoders. Optional LVDS clock support lets `ltdc_crtc_mode_valid()` consider the LVDS pixel clock. DRM userspace interacts through atomic KMS planes, CRTC, gamma/CLUT, zpos, rotation, alpha, color properties, and CRC source `"auto"` when supported.

## Risks
Hardware behavior varies substantially by LTDC version; incorrect `caps` selection can misprogram layer offsets or unsupported features. Some YCbCr and flexible-format paths are version-limited. Plane address calculations cast DMA addresses to 32 bits, matching current DMA mask expectations but risky for wider addressing. Runtime PM must be active before mode programming register access. Error counters are shared between IRQ and plane update paths and protected only around counter updates.

## Test/Build Signals
Build with `CONFIG_DRM_STM` should compile this file into `stm-drm`. Runtime tests should cover probe on supported HW IDs, panel/bridge attachment, atomic modesets, multiple planes, alpha/zpos, YCbCr formats on v4 hardware, reflection rotation, suspend/resume, vblank events, CRC capture, and FIFO underrun diagnostics.
