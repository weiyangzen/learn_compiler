# Research: sources/linux/drivers/gpu/drm/mxsfb/lcdif_drv.c

## Purpose

This file is the platform DRM driver for the newer i.MX LCDIFv3 controller, exposed as `imx-lcdif`. It owns device probing, DRM device allocation, resource acquisition, bridge attachment, interrupt handling, runtime/system power management, and registration of the KMS pipeline implemented in `lcdif_kms.c`.

## Important APIs/Data Structures

- `lcdif_driver` is the `struct drm_driver` with GEM DMA, fbdev DMA, modeset, and atomic support.
- `lcdif_dt_ids` binds the driver to `fsl,imx8mp-lcdif` and `fsl,imx93-lcdif`.
- `struct lcdif_drm_private` is allocated in `lcdif_load()` and attached through `drm->dev_private`.
- `lcdif_attach_bridge()` creates one DRM encoder per device-tree endpoint and attaches the remote bridge.
- `lcdif_irq_handler()` handles LCDIF D0 interrupt status, especially vertical blank.

## Control Flow

Probe allocates a DRM device, calls `lcdif_load()`, registers it with DRM, and then starts generic client setup. `lcdif_load()` maps MMIO, gets the pixel, AXI, and display AXI clocks, sets a 36-bit coherent DMA mask, initializes mode config, calls `lcdif_kms_init()`, initializes vblank, attaches bridges, configures mode limits, installs the IRQ handler, and starts HPD polling. Interrupt flow reads `LCDC_V8_INT_STATUS_D0`, reports vblank only after shadow load is no longer pending, then clears handled status bits. Remove unregisters the DRM device, performs atomic shutdown, unloads helper state, and drops the DRM reference.

## Dependencies

The file depends on Linux platform, device-tree graph, clock, DMA, IRQ, and runtime PM APIs. DRM dependencies include mode config, atomic helpers, bridge helpers, GEM DMA, fbdev DMA, vblank, polling, and client setup. It depends locally on `lcdif_drv.h`, `lcdif_regs.h`, and the exported `lcdif_kms_init()`.

## Integration Points

Device-tree endpoints determine external bridge/connector integration. Runtime PM controls all three LCDIF clock domains. The IRQ path integrates with DRM vblank accounting and event delivery configured by `lcdif_kms.c`. The KMS init path supplies the CRTC and primary plane that the bridge encoders target.

## Risks

Bridge discovery assumes endpoint IDs map correctly to `devm_drm_of_get_bridge()`. Vblank reporting is suppressed while `CTRLDESCL0_5_SHADOW_LOAD_EN` is set, so incorrect shadow-load handling can stall page-flip events. Runtime PM ordering is sensitive because the register block requires AXI/control clocks before MMIO access. The driver uses managed resources heavily, but the DRM device lifetime still requires explicit unload and `drm_dev_put()`.

## Test/Build Signals

Build coverage comes from compiling the `imx-lcdif` platform driver with DRM, OF graph, bridge, and GEM DMA helpers enabled. Probe success should show a registered DRM device, attached bridge/connector, and an installed IRQ. Runtime signals include working vblank/page-flip events, HPD polling, suspend/resume without clock imbalance, and successful modes on `fsl,imx8mp-lcdif` or `fsl,imx93-lcdif` device-tree nodes.
