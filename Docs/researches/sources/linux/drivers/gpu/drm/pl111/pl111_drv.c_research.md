# Research: sources/linux/drivers/gpu/drm/pl111/pl111_drv.c

## Purpose
This file is the AMBA/DRM entry point for the ARM PL110/PL111 CLCD driver. It allocates the DRM device, chooses the correct controller variant, wires panel or bridge discovery into simple KMS, sets up reserved memory handling, IRQs, GEM DMA operations, fbdev client setup, and module registration.

## Important APIs/data structures
- `pl111_modeset_init()` initializes `drm_mode_config`, discovers OF graph endpoints, wraps panels with `drm_panel_bridge_add_typed()`, calls `pl111_display_init()`, attaches the bridge, and initializes vblank unless the variant marks it broken.
- `pl111_gem_import_sg_table()` blocks PRIME imports when `priv->use_device_memory` is true, then delegates to `drm_gem_dma_prime_import_sg_table()`.
- `pl111_amba_probe()`, `pl111_amba_remove()`, and `pl111_amba_shutdown()` are the AMBA lifecycle callbacks.
- `pl110_variant`, `pl111_variant`, and `pl110_nomadik_variant` define supported formats, default fb depth, register layout quirks, and vblank or bitmux quirks.

## Control flow
Probe allocates `pl111_drm_dev_private`, allocates `drm_device`, initializes reserved memory and bandwidth policy, chooses PL110 versus PL111 register offsets, maps MMIO, lets Versatile and Nomadik helpers adjust board state, disables interrupts, requests the IRQ, initializes modesetting, registers the DRM device, and starts the DRM client setup. Remove unregisters, shuts down atomic state, removes a panel bridge when present, releases the DRM device, and releases reserved memory.

## Dependencies
The file depends on AMBA, OF graph, reserved memory, DRM atomic helpers, DRM panel/bridge helpers, GEM DMA helpers, fbdev DMA helpers, and private PL111 declarations from `pl111_drm.h`, `pl111_versatile.h`, and `pl111_nomadik.h`.

## Integration points
It is the owner of the `drm_driver` and `amba_driver` objects. Display setup is delegated to `pl111_display_init()` and `pl111_irq()`, while board-specific setup is delegated to `pl111_versatile_init()` and `pl111_nomadik_init()`. The panel bridge connector is stored in `priv` for later cleanup.

## Risks
Endpoint discovery intentionally continues after nonfatal errors, so failure reporting can be noisy but still produce a working bridge. The source-level TODOs call out a pageflip/vsync race, lack of boot-state readback, and missing `CLKSEL` support. PRIME import is deliberately unavailable with device-specific reserved memory, which can surprise generic dma-buf users.

## Test/build signals
Build coverage requires `CONFIG_ARM_AMBA` and DRM PL111 objects. Runtime signals are probe logs for reserved memory, endpoint panel or bridge discovery, Versatile/Nomadik setup logs, `drm_vblank_init()` success unless `broken_vblank` is set, and successful `drm_dev_register()`.
