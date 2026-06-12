# Research: sources/linux/drivers/gpu/drm/gma500/gma_device.c

## Purpose
This file provides a helper for reading the GMA core frequency from PCI sideband configuration and storing it in driver-private state.

## Important APIs/Data Structures
The only exported function is `gma_get_core_freq(struct drm_device *dev)`. It writes a sideband message to root PCI config register `0xD0`, reads the result from `0xD4`, and maps low bits to MHz values in `dev_priv->core_freq`.

## Control Flow
The function finds the PCI root device for the DRM device's domain, writes the Cedarview sideband read command, reads `clock`, releases the root PCI device, then switches on `clock & 0x07` to assign 100, 133, 150, 178, 200, or 266 MHz.

## Dependencies
Depends on PCI config-space access, the DRM device being backed by a PCI device, and `drm_psb_private` from `psb_drv.h`.

## Integration Points
Called by `cdv_chip_setup()` before BIOS/output initialization. The stored core frequency can be used by display, watermark, or power code elsewhere in the driver.

## Risks
No NULL check is performed for the root PCI device returned by `pci_get_domain_bus_and_slot()`. The sideband command is hardcoded and platform-specific. Unknown bit patterns default to 266 for 5-7 and 0 only through an unreachable default after masking.

## Test/Build Signals
Runtime signal is a plausible `dev_priv->core_freq` on Cedarview hardware. Build signal is successful compilation with PCI and DRM private state definitions.
