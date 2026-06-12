# Research: sources/linux/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_dc.h

## Purpose
`atmel_hlcdc_dc.h` is the shared private interface for the Atmel HLCDC DRM driver. It defines register fields, layer descriptors, DMA descriptors, controller state, operation hooks, and cross-file function declarations.

## Important APIs/Data Structures
Important structures include `atmel_hlcdc_layer_cfg_layout`, `atmel_hlcdc_dma_channel_dscr`, `atmel_hlcdc_layer_desc`, `atmel_hlcdc_layer`, `atmel_hlcdc_plane`, `atmel_hlcdc_dc`, `atmel_lcdc_dc_ops`, and `atmel_hlcdc_dc_desc`. Inline helpers wrap regmap layer register, config, and CLUT access.

## Control Flow
The header has no high-level execution flow, but its inline helpers compute register addresses from `regs_offset`, `cfgs_offset`, and `clut_offset`. The ops table dispatches HLCDC versus XLCDC differences for scaler setup, buffer update, atomic enable/disable, CSC init, and IRQ diagnostics.

## Dependencies
It depends on Linux regmap and DRM plane types. The register macros depend on HLCDC/XLCDC hardware layouts and DMA descriptor ordering.

## Integration Points
All Atmel HLCDC source files include this header. Descriptor data in `atmel_hlcdc_dc.c` drives plane programming in `atmel_hlcdc_plane.c`, CRTC limits in `atmel_hlcdc_crtc.c`, and output setup in `atmel_hlcdc_output.c`.

## Risks
Descriptor layout values of zero mean unsupported, so valid register index zero cannot be represented for layout members. DMA descriptor field order and 64-bit alignment are hardware ABI requirements.

## Test/Build Signals
Compile/link coverage across the four-object driver validates declarations. Runtime signals include correct per-layer register writes, DMA descriptor fetches, CSC setup, and CLUT updates across supported SoCs.
