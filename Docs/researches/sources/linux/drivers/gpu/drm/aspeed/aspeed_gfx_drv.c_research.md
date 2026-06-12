# Research: sources/linux/drivers/gpu/drm/aspeed/aspeed_gfx_drv.c

## Purpose
`aspeed_gfx_drv.c` is the ASPEED GFX platform DRM driver, handling OF matching, resource acquisition, DRM registration, vblank IRQs, sysfs controls, and module registration.

## Important APIs/Data Structures
- `struct aspeed_gfx_config` carries SoC-specific DAC, interrupt-clear, VGA scratch, threshold, and scanline-limit values.
- OF matches cover `aspeed,ast2400-gfx`, `aspeed,ast2500-gfx`, and `aspeed,ast2600-gfx`.
- `aspeed_gfx_driver` uses GEM DMA and fbdev DMA helper operations.
- Sysfs attributes expose `dac_mux` and `vga_pw`.

## Control Flow
Probe allocates `struct aspeed_gfx`, calls `aspeed_gfx_load()`, creates sysfs files, registers the DRM device, and starts DRM clients. Load maps MMIO, reads match data, obtains the SCU regmap, initializes reserved memory and DMA mask, deasserts reset, enables the clock, clears control registers, initializes mode config/vblank/output/pipe, and requests the IRQ. Remove unregisters DRM, removes sysfs, unloads polling, and shuts down atomic state.

## Dependencies
It depends on platform devices, OF/syscon, reset/clock APIs, DMA mapping, DRM KMS/GEM helpers, and the local pipe/output helpers.

## Integration Points
This file is the module entry point through `drm_module_platform_driver()` and wires the hardware resources into `aspeed_gfx_crtc.c` and `aspeed_gfx_out.c`.

## Risks
Failure cleanup is partly manual around sysfs and unload. `dac_mux_store()` returns `0` on negative regmap update, which can hide a write failure from userspace.

## Test/Build Signals
Build as module/built-in and test platform probe with valid device-tree resources, IRQ vblank handling, sysfs read/write behavior, DRM registration, and shutdown/remove paths.
