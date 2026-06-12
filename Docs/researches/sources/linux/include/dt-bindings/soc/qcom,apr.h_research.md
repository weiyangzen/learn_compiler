# Research: sources/linux/include/dt-bindings/soc/qcom,apr.h

## Purpose
Defines device-tree SoC binding constants for Qualcomm APR service/domain constants. The header gives DTS authors and drivers a shared numeric vocabulary for SoC-specific modes, domains, routes, or services.

## Important APIs/data structures
The public API is 19 preprocessor constants. Main namespaces are `APR_SVC`, `APR_DOMAIN`; representative constants are `APR_DOMAIN_SIM`, `APR_DOMAIN_PC`, `APR_DOMAIN_MODEM`, `APR_DOMAIN_ADSP`, `APR_DOMAIN_APPS`, `APR_DOMAIN_MAX`, `APR_SVC_ADSP_CORE`, `APR_SVC_AFE`, `APR_SVC_VSM`, `APR_SVC_VPM`, `APR_SVC_ASM`, `APR_SVC_ADM`, `APR_SVC_ADSP_MVM`, `APR_SVC_ADSP_CVS`. There are no C structs or callable functions.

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
