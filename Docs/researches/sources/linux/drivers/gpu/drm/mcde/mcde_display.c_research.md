# Research: sources/linux/drivers/gpu/drm/mcde/mcde_display.c

## Purpose
This file implements the MCDE display pipeline as a `drm_simple_display_pipe`. It configures one practical hardware path from external source 0 through overlay 0, channel 0, FIFO A, and either DSI formatter 0 or DPI formatter 0.

## Important APIs and Data Structures
External APIs are `mcde_display_irq()`, `mcde_display_disable_irqs()`, and `mcde_display_init()`. Internal enums model FIFOs, channels, external sources, overlays, and formatters. The pipe callbacks in `mcde_display_funcs` provide mode checking, enable/disable, framebuffer update, and vblank enable/disable.

## Control Flow
Mode checking rejects unaligned framebuffer addresses and pitches that do not exactly match `hdisplay * cpp`, and marks mode changes when framebuffer format changes. Enable powers `epod`, clears interrupts, calculates DPI or DSI timing, drains FIFO A, configures source/overlay/channel/FIFO/formatter registers, enables the DSI bridge or FIFO clock, arms TE capture if needed, turns vblank on, starts FIFO flow for non-oneshot modes, and enables MCDE auto clock gating. Update arms or sends vblank events, writes framebuffer base addresses, and starts flow if idle. Disable turns vblank off, drains FIFO flow, disables DSI or FIFO clock, completes pending events, disables `epod`, and waits for power-down.

## Dependencies
The code depends on DRM simple KMS, DMA framebuffer helpers, GEM DMA helpers, DSI helpers, bridge/panel connectors, vblank helpers, regulators, clocks, and MCDE register macros. It calls `mcde_dsi_enable()`, `mcde_dsi_disable()`, `mcde_dsi_irq()`, and `mcde_dsi_te_request()` from the DSI file.

## Integration Points
`mcde_drv.c` calls `mcde_display_init()` during modeset setup and routes top-level IRQs to `mcde_display_irq()`. `mcde_dsi.c` provides the bridge and DSI host used by the DSI branch. The FIFO divider clocks from `mcde_clk_div.c` are used for DPI output.

## Risks
Only a narrow hardware subset is implemented: one overlay, one channel, FIFO A, and formatter 0. Pitch must equal visible width times bytes per pixel because there is no pitch register. Several mode calculations are based on vendor code and contain FIXME/TODO comments, especially for DSI packet sizing, DPI muxing, and oneshot/TE modes. Power sequencing must be correct because registers are unavailable when `epod` is disabled.

## Test and Build Signals
Build coverage comes from `CONFIG_DRM_MCDE`. Runtime signals include successful `drm_simple_display_pipe_init()`, visible output on DSI or DPI panels, correct vblank event delivery, no FIFO drain timeouts, logs for first display update, and interrupt logs for VCMP/TE paths.
