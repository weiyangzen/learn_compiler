# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-drv.c

## Purpose
This file is the main i.MX8 DC DRM platform driver and component master. It registers the DRM device, binds subcomponents, initializes KMS, handles PM, and registers all DC subdrivers.

## Important APIs/Data Structures
- `struct dc_priv`: stores the registered DRM device pointer and configuration clock.
- `dc_drm_driver`: DRM driver features and GEM DMA/fbdev operations.
- Component master callbacks `dc_drm_bind()` and `dc_drm_unbind()`.
- Platform driver arrays and module init/exit register the DC master and subdrivers.

## Control Flow
Probe obtains the config clock, sets a 32-bit DMA mask, enables runtime PM, populates child devices, builds a component match list excluding the interrupt controller, and registers the component master. Bind allocates `dc_drm_device`, binds all components, runs post-bind wiring, initializes KMS, registers the DRM device, and starts the DRM client setup. Unbind/unplug shuts down atomic state and KMS. Runtime PM toggles the config clock; system sleep delegates to DRM mode config suspend/resume.

## Dependencies
- Linux component, OF platform, clocks, DMA mask, PM runtime, and platform driver infrastructure.
- DRM core, GEM DMA helpers, fbdev DMA helpers, managed DRM allocation, and atomic helpers.
- Local DC subdriver platform drivers and KMS helpers.

## Integration Points
- Owns the master device for all DC subcomponents.
- Calls `dc_de_post_bind()` and `dc_pe_post_bind()` to connect parent/child block pointers.
- Registers `imx8-dc` as a DRM device and default client using XRGB8888.

## Risks
- Component matching walks children and grandchildren; unexpected device-tree structure can omit components.
- `dc_suspend()` and shutdown assume `priv->drm` is valid after successful bind.
- Runtime PM clock state must match subdevice register access expectations.

## Test/Build Signals
- Probe logs component, KMS, and DRM registration failures.
- Module init/link verifies all subdriver symbols from the Makefile are present.
- Runtime suspend/resume validates config clock handling.
