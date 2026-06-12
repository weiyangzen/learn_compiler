# Research: sources/linux/include/dt-bindings/soc/bcm2835-pm.h

## Purpose
Defines device-tree SoC binding constants for Broadcom BCM2835 power-domain IDs. The header gives DTS authors and drivers a shared numeric vocabulary for SoC-specific modes, domains, routes, or services.

## Important APIs/data structures
The public API is 18 preprocessor constants. Main namespaces are `BCM2835_POWER`, `BCM2835_RESET`; representative constants are `BCM2835_POWER_DOMAIN_GRAFX`, `BCM2835_POWER_DOMAIN_GRAFX_V3D`, `BCM2835_POWER_DOMAIN_IMAGE`, `BCM2835_POWER_DOMAIN_IMAGE_PERI`, `BCM2835_POWER_DOMAIN_IMAGE_ISP`, `BCM2835_POWER_DOMAIN_IMAGE_H264`, `BCM2835_POWER_DOMAIN_USB`, `BCM2835_POWER_DOMAIN_DSI0`, `BCM2835_POWER_DOMAIN_DSI1`, `BCM2835_POWER_DOMAIN_CAM0`, `BCM2835_POWER_DOMAIN_CAM1`, `BCM2835_POWER_DOMAIN_CCP2TX`, `BCM2835_POWER_DOMAIN_HDMI`, `BCM2835_POWER_DOMAIN_COUNT`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated through SoC-specific DTS properties and provider drivers that decode the numeric values for power domains, boot modes, protocol muxes, display routes, or firmware services.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
