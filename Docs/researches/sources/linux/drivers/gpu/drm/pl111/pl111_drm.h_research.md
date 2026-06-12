# Research: sources/linux/drivers/gpu/drm/pl111/pl111_drm.h

## Purpose

`pl111_drm.h` is the shared private header for the PL111 DRM driver. It defines CLCD register offsets, timing/control bitfields, variant metadata, driver-private state, and function prototypes shared across PL111 source files.

## Important APIs/Data Structures

- Register offsets: `CLCD_TIM0`, `CLCD_TIM1`, `CLCD_TIM2`, `CLCD_TIM3`, upper/lower framebuffer bases, PL110 and PL111 interrupt/control/cursor registers, and palette offsets.
- Timing bitfields: `TIM2_PCD_*`, `TIM2_CLKSEL`, `TIM2_ACB_MASK`, sync polarity bits, pixel clock edge, output enable, bypass divider, and high divider bits.
- Control bits: LCD enable/power, bpp encodings, TFT/mono/dual flags, BGR/endian flags, vcomp, DMA FIFO timing, watermark, and ST Micro bitmux extensions.
- `struct pl111_variant_data`: per-IP variant capabilities including PL110/LCDC flags, broken clock/vblank flags, external BGR routing, ST bitmux control, supported DRM formats, and default framebuffer depth.
- `struct pl111_drm_dev_private`: driver state containing DRM device, connector/panel/bridge, simple display pipe, register mapping, bandwidth limit, interrupt/control register offsets, clock/divider, TIM2 spinlock, variant pointer, variant hooks, and memory-placement flag.
- Prototypes: `pl111_display_init()`, `pl111_irq()`, and `pl111_debugfs_init()`.

## Control Flow

The header itself has no runtime control flow. Source files use its definitions to initialize the driver private state, program display timings/control, service IRQs, and register debugfs files. Variant data drives conditional behavior in display setup and platform-specific companion files.

## Dependencies

It includes Linux clock provider and interrupt headers plus DRM bridge, connector, encoder, GEM, panel, and simple KMS helper headers. It assumes Linux bit macros are available through the included headers.

## Integration Points

This header is the common contract between PL111 core driver code, display code, debugfs, and platform variant files such as Versatile and Nomadik support. The Makefile conditionally builds some users of these declarations.

## Risks

Register aliases differ between PL110 and PL111, so callers must use the correct `priv->ctrl` and `priv->ienb` offsets for the active variant. Variant flags must accurately model hardware quirks, especially broken clock dividers, broken vblank, BGR routing, and ST bitmux behavior. The `pl111_debugfs_init()` prototype requires either conditional calls or object selection when debugfs is disabled.

## Test/Build Signals

Build signals include all PL111 objects compiling with this header across debugfs and Nomadik configurations. Runtime signals include correct mode programming on PL110/PL111/ST variants, IRQ handling through the selected interrupt registers, clock divider locking, and debugfs register dumps matching these offsets.
