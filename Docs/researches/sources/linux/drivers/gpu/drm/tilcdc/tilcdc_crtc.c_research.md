# Research: sources/linux/drivers/gpu/drm/tilcdc/tilcdc_crtc.c

## Purpose
Implements the CRTC for TI LCDC: mode programming, clock setup, palette loading, scanout DMA address updates, enable/disable sequencing, vblank/page-flip handling, IRQ processing, sync-lost recovery, and CRTC allocation.

## Important APIs/Data Structures
Private `struct tilcdc_crtc` embeds `drm_crtc` and tracks primary plane, pending event, enable lock, frame-done wait state, IRQ lock, last vblank timing, deferred framebuffer, palette DMA memory, and recovery work. Public APIs are `tilcdc_crtc_create`, `tilcdc_crtc_irq`, `tilcdc_crtc_update_clk`, `tilcdc_crtc_shutdown`, and `tilcdc_crtc_update_fb`.

## Control Flow
Enable powers the device, resets rev2 hardware, programs mode/timings/format/clock/palette/scanout, enables IRQs, starts raster DMA, and turns vblank on. Disable stops raster, waits for frame done, sends pending events, disables IRQs, and releases PM. IRQ handling clears status, handles EOF/vblank, deferred flips, palette load completion, underflow, sync-lost recovery, frame-done wakeups, and rev2 EOI.

## Dependencies
Uses DRM atomic, CRTC, framebuffer DMA, GEM DMA, managed CRTC allocation, vblank, PM runtime, DMA coherent allocation, OF graph, delay, and tilcdc register helpers.

## Integration Points
Created by `tilcdc_drv.c`; primary plane updates call `tilcdc_crtc_update_fb`; top-level IRQ dispatch calls `tilcdc_crtc_irq`; cpufreq notifications call `tilcdc_crtc_update_clk`.

## Risks
Hardware timing bit packing differs by revision. Page flips near vblank are deferred to avoid unsafe DMA address writes. Sync-lost flood recovery disables and re-enables the CRTC. Palette load timeout and frame-done timeout indicate hardware sequencing issues.

## Test/Build Signals
Expected signals are valid modes only, stable vblank/page-flip events, successful palette load, no FIFO underflow/sync-lost floods, and correct behavior on rev1 and rev2 LCDC.
