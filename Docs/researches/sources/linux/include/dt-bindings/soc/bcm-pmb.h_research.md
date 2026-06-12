# Research: sources/linux/include/dt-bindings/soc/bcm-pmb.h

## Purpose
Defines device-tree SoC binding constants for Broadcom PMB bus IDs. The header gives DTS authors and drivers a shared numeric vocabulary for SoC-specific modes, domains, routes, or services.

## Important APIs/data structures
The public API is 5 preprocessor constants. Main namespaces are `BCM_PMB`; representative constants are `BCM_PMB_PCIE0`, `BCM_PMB_PCIE1`, `BCM_PMB_PCIE2`, `BCM_PMB_HOST_USB`, `BCM_PMB_SATA`. There are no C structs or callable functions.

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
