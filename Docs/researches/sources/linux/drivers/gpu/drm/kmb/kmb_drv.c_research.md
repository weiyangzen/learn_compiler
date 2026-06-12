# Research: sources/linux/drivers/gpu/drm/kmb/kmb_drv.c

## Purpose
This file is the Keem Bay DRM platform driver. It owns probe/remove, hardware resource mapping, clock/syscon setup, DRM mode configuration, IRQ handling, runtime/system PM glue, and DRM device registration.

## Important APIs/Data Structures
Important helpers include `kmb_initialize_clocks`, `kmb_map_mmio`, `kmb_hw_init`, `kmb_setup_mode_config`, `handle_lcd_irq`, `kmb_irq_install`, `kmb_remove`, and `kmb_probe`. `kmb_driver` declares a GEM/DMA/KMS/atomic DRM driver. PM hooks store/restore atomic state using DRM atomic suspend/resume.

## Control Flow
Probe resolves the DSI endpoint from device tree, initializes the DSI host/bridge early to handle bridge probe deferral, allocates `struct kmb_drm_private`, initializes DSI state, maps LCD/MIPI MMIO, enables clocks and MSS syscon bits, initializes mode config/CRTC/encoder/vblank, installs LCD IRQ, starts polling, registers the DRM device, and sets up DRM clients. IRQ handling services EOF, line compare, vertical compare, and DMA error bits; it defers layer disable to EOF and recovers video-layer underflow by flushing FIFO, disabling/re-enabling DMA, and handling vblank. Remove unregisters DRM, tears down polling, IRQs, PM, reserved memory, clocks, DSI host, and atomic state.

## Dependencies
It depends on platform/OF graph APIs, reserved memory, syscon/regmap, clocks, runtime PM, DRM core/helpers, GEM DMA helpers, and local KMB DSI/register headers.

## Integration Points
The file glues `kmb_crtc.c`, `kmb_plane.c`, and `kmb_dsi.c` into one platform driver matched by `intel,keembay-display`. It uses the DSI child platform device and bridge discovered through OF graph.

## Risks
Several error paths return `-1` instead of a precise errno and some helper return values, such as `kmb_initialize_clocks`, are not always checked by callers. IRQ recovery is hardware-specific and uses shared mutable fields under a spinlock. Probe deferral depends on global DSI host/bridge state from `kmb_dsi.c`.

## Test/Build Signals
Build requires DRM KMS/GEM DMA/MIPI helpers. Runtime signals include successful DT graph discovery, DSI bridge attach after deferred probe, LCD IRQ installation, DRM device registration, vblank handling, underflow recovery logs, and clean suspend/resume.
