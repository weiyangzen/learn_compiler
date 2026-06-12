# Research: sources/linux/include/dt-bindings/soc/bcm6362-pm.h

## Purpose
Defines device-tree SoC binding constants for Broadcom BCM6362 power-domain IDs. The header gives DTS authors and drivers a shared numeric vocabulary for SoC-specific modes, domains, routes, or services.

## Important APIs/data structures
The public API is 14 preprocessor constants. Main namespaces are `BCM6362_POWER`; representative constants are `BCM6362_POWER_DOMAIN_SAR`, `BCM6362_POWER_DOMAIN_IPSEC`, `BCM6362_POWER_DOMAIN_MIPS`, `BCM6362_POWER_DOMAIN_DECT`, `BCM6362_POWER_DOMAIN_USBH`, `BCM6362_POWER_DOMAIN_USBD`, `BCM6362_POWER_DOMAIN_ROBOSW`, `BCM6362_POWER_DOMAIN_PCM`, `BCM6362_POWER_DOMAIN_PERIPH`, `BCM6362_POWER_DOMAIN_ADSL_PHY`, `BCM6362_POWER_DOMAIN_GMII_PADS`, `BCM6362_POWER_DOMAIN_FAP`, `BCM6362_POWER_DOMAIN_PCIE`, `BCM6362_POWER_DOMAIN_WLAN_PADS`. There are no C structs or callable functions.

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
