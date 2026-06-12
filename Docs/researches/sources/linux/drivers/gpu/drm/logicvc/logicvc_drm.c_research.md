# Research: sources/linux/drivers/gpu/drm/logicvc/logicvc_drm.c

## Purpose
Main platform driver for LogiCVC. It parses device-tree configuration, maps registers through regmap, prepares clocks, initializes DRM/KMS components, handles interrupts, registers the DRM device, and tears down resources.

## Important APIs/Data Structures
Key pieces include `logicvc_drm_driver`, `logicvc_drm_irq_handler()`, `logicvc_drm_config_parse()`, clock prepare/unprepare helpers, capability matching with `logicvc_drm_caps_match()`, and platform probe/remove/shutdown callbacks. It defines supported OF compatibles and uses `DEFINE_DRM_GEM_DMA_FOPS` plus DMA GEM dumb create support.

## Control Flow
Probe initializes reserved memory, obtains a parent syscon regmap or maps its own MMIO resource, gets IRQ, allocates `struct logicvc_drm`, matches IP version, prepares clocks, requests IRQ, parses config, initializes mode config, layers, CRTC, interface, KMS mode config, registers DRM, and starts DRM clients. Remove unregisters, shuts down atomic state, finalizes mode polling, disables clocks, and releases reserved memory.

## Dependencies
Depends on platform device, OF, reserved memory, syscon/regmap, clocks, DRM atomic/KMS/GEM DMA/fbdev helpers, and all local LogicVC units.

## Integration Points
This is the root integration point for the driver. It wires `logicvc_layer`, `logicvc_crtc`, `logicvc_interface`, and `logicvc_mode` into a registered DRM device and routes V_SYNC interrupts to CRTC vblank handling.

## Risks
Failure unwinding must release clocks and reserved memory in all probe error paths. Capability matching currently accepts major versions 3, 4, and 5, but OF table lists specific 3.02.a and 4.01.a compatibles. Dumb buffer pitch is forced from configured row stride, which can surprise generic clients if configuration is wrong.

## Test/Build Signals
Build signal is a linked platform DRM module. Runtime signals include OF probe success, log of LogiCVC version, IRQ registration, DRM device registration, and fbdev/client setup.
