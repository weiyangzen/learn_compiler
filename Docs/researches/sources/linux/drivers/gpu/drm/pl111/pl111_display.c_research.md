# Research: sources/linux/drivers/gpu/drm/pl111/pl111_display.c

## Purpose

`pl111_display.c` implements the display pipeline for the ARM PL111/PL110 CLCD DRM driver. It handles vblank IRQs, simple display pipe validation/enable/disable/update callbacks, CLCD timing and control register programming, framebuffer base updates, vblank event delivery, and an internal pixel-clock divider.

## Important APIs/Data Structures

- `pl111_irq()`: IRQ handler that reads `CLCD_PL111_MIS`, handles `CLCD_IRQ_NEXTBASE_UPDATE` as vblank, clears interrupts through `CLCD_PL111_ICR`, and returns `IRQ_HANDLED` or `IRQ_NONE`.
- `pl111_display_funcs`: `drm_simple_display_pipe_funcs` with `.mode_valid`, `.check`, `.enable`, `.disable`, `.update`, and conditional vblank callbacks.
- `pl111_display_init()`: initializes the pixel clock divider and simple display pipe.
- Clock divider helpers: `pl111_clk_div_choose_div()`, `pl111_clk_div_determine_rate()`, `pl111_clk_div_recalc_rate()`, `pl111_clk_div_set_rate()`, and `pl111_clk_div_ops`.
- The implementation depends on `struct pl111_drm_dev_private` fields such as `regs`, `clk`, `clk_div`, `tim2_lock`, `connector`, `bridge`, and `variant`.

## Control Flow

Mode validation estimates memory bandwidth from mode clock, resolution, totals, and variant framebuffer depth, rejecting modes that exceed `priv->memory_bw`. Atomic check enforces 16-pixel horizontal alignment, dword-aligned framebuffer base, pitch equal to `hdisplay * cpp`, and forces a mode change if the framebuffer format changes.

Enable sets the pixel clock rate, enables the clock, computes timing register values, programs `CLCD_TIM0/1/2/3`, applies sync polarity, data-enable polarity, pixel-edge selection, grayscale handling, bridge setup-time compensation, and variant-specific ST bitmux settings. It then derives the CLCD control value from DRM framebuffer format and variant flags, writes enable without power, waits 20 ms, calls optional variant enable hook, sets `CNTL_LCDPWR`, and enables vblank unless the variant has broken vblank.

Disable turns vblank off, clears `CNTL_LCDPWR`, waits 20 ms, calls optional variant disable hook, clears the control register, and disables the pixel clock. Update writes the framebuffer DMA address to `CLCD_UBAS` and arms or sends pending vblank events. Vblank enable/disable write the next-base-update interrupt bit to `priv->ienb`.

Clock divider initialization gets the `clcdclk` parent. Broken-divider variants use it directly; otherwise a `clk_hw` named `pl111_div` is registered and programs divider bits in `CLCD_TIM2` under `tim2_lock`.

## Dependencies

This file depends on DRM simple KMS helpers, DRM GEM DMA framebuffer helpers, vblank/event infrastructure, common clock APIs, OF graph/connector bus flags, media bus formats, bridge timings, and PL111 register/variant definitions in `pl111_drm.h`.

## Integration Points

It integrates with the driver private data from `pl111_drv.o`, connector/bridge/panel setup from companion files, variant hooks for platform-specific enable/disable behavior, the IRQ registration path through `pl111_irq()`, and KMS initialization through `drm_simple_display_pipe_init()`.

## Risks

Risks include incorrect format-to-control bit mapping across PL110, PL111, and ST LCDC variants; races on `CLCD_TIM2` between clock and enable paths, mitigated by `tim2_lock`; lack of a pitch register causing strict pitch requirements; vblank breakage on variants marked `broken_vblank`; bridge timing compensation depending on empirical setup-time behavior; and framebuffer format changes requiring full mode changes to avoid flicker.

## Test/Build Signals

Build signals require `CONFIG_DRM_PL111` and common clock/DRM helper APIs. Runtime tests should cover mode validation bandwidth rejection, each supported pixel format per variant, grayscale bus format handling, bridge timing edge inversion, vblank IRQ delivery, page flips updating `CLCD_UBAS`, suspend/disable/enable sequencing, and divider rate programming including broken-divider variants.
