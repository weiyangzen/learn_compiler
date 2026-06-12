# Research: sources/linux/drivers/gpu/drm/arm/hdlcd_drv.c

## Purpose
Provides the platform/component DRM driver for ARM HDLCD. It owns device allocation, resource mapping, IRQ install/uninstall, mode config setup, component binding to the output encoder, runtime/system integration, debugfs, and module registration.

## Important APIs/Data Structures
- `hdlcd_driver` is the DRM driver with GEM DMA and fbdev helper operations.
- `hdlcd_drm_bind()` and `hdlcd_drm_unbind()` are component master lifecycle hooks.
- `hdlcd_load()` maps MMIO, checks hardware ID, sets DMA mask, creates the CRTC, and installs IRQ handling.
- `hdlcd_irq()` handles interrupt status, debug counters, vblank dispatch, and interrupt acknowledge.
- `hdlcd_mode_config_funcs` provides framebuffer creation and atomic check/commit callbacks.

## Control Flow
Platform probe discovers the single output endpoint and registers a component master. Binding allocates `struct hdlcd_drm_private`, initializes mode config, loads hardware resources, stores the CRTC OF port, binds child encoder components, enables runtime PM, initializes vblank, disables any firmware-left scanout before removing conflicting aperture devices, resets mode config, starts polling, registers the DRM device, and creates client helpers. Unbind reverses those steps: unregister, stop polling, unbind components, shut down atomic state, remove IRQs, disable runtime PM, and release reserved memory.

## Dependencies
- Linux component framework, platform devices, OF graph, reserved memory, clocks, IRQs, DMA masks, runtime PM, and aperture takeover.
- DRM core, atomic helpers, GEM DMA helpers, fbdev DMA helpers, KMS polling, debugfs, and vblank APIs.
- Local HDLCD CRTC setup from `hdlcd_crtc.c` and register access from `hdlcd_drv.h`.

## Integration Points
- Output encoders are matched through the remote OF graph node from port 0.
- Optional reserved framebuffer memory is attached with `of_reserved_mem_device_init()`.
- Debugfs adds `interrupt_count` and `clocks` entries when enabled.
- `drm_client_setup()` creates default client/fbdev behavior after registration.

## Risks
- Error unwinding crosses CRTC cleanup, IRQ uninstall, component unbind, PM, and reserved-memory release; ordering mistakes can leak resources or touch disabled MMIO.
- IRQ debug counters are compiled only with `CONFIG_DEBUG_FS`; behavior and interrupt masks differ between debug and non-debug builds.
- The driver assumes the version product ID matches `HDLCD_PRODUCT_ID`; mismatched DT/hardware fails binding.

## Test/Build Signals
- Build requires HDLCD DRM and related DRM helper options.
- Probe logs should show `found ARM HDLCD version`.
- Runtime health signals are DRM device registration, vblank IRQ handling, stable debugfs interrupt counters, and successful removal of simple-framebuffer conflicts when firmware left HDLCD enabled.
