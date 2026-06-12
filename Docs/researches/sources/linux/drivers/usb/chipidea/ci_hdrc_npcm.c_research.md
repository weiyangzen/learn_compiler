# Research: sources/linux/drivers/usb/chipidea/ci_hdrc_npcm.c

## Purpose
`ci_hdrc_npcm.c` is the Nuvoton NPCM ChipIdea device-controller glue driver. It enables an optional clock, sets platform flags for NPCM UDC behavior, registers the generic ChipIdea core, and provides a reset notification hook.

## Important APIs/Data Structures
`struct npcm_udc_data` stores the child `ci_hdrc` platform device, optional core clock, and embedded platform data. The main callbacks are `npcm_udc_probe`, `npcm_udc_remove`, and `npcm_udc_notify_event`.

## Control Flow
Probe allocates private data, obtains and enables the optional core clock, fills platform data with device name, default capability offset, aligned-DMA and force-VBUS-active flags, UTMI PHY mode, and notify callback, then calls `ci_hdrc_add_device`. Runtime PM is enabled with no callbacks. Remove disables runtime PM, removes the child core device, and disables the clock. On controller reset notification, it clears all USBMODE bits before generic core configuration proceeds.

## Dependencies
It depends on platform devices, optional clocks, runtime PM, OF matching, ChipIdea platform data, and register helpers from `ci.h`.

## Integration Points
The driver matches `nuvoton,npcm750-udc` and `nuvoton,npcm845-udc`. The child core consumes the parent resources and the platform data. The reset notification is an integration point with `core.c` and `hw_device_reset`.

## Risks
The private `ci->ci` child pointer is not assigned after successful `ci_hdrc_add_device` in this snapshot, yet remove calls `ci_hdrc_remove_device(ci->ci)`. That appears to risk removing a NULL or stale child pointer. The driver also forces VBUS active always, so it is suitable for device-only assumptions and not external VBUS sensing.

## Test/Build Signals
Build signals include OF platform and ChipIdea core availability. Runtime signals include successful clock enable, child core registration, reset notification clearing USBMODE, and a remove/unbind test to catch the child-pointer lifetime issue.
