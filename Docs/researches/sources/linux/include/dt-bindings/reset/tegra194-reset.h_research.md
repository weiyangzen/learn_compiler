# Research: sources/linux/include/dt-bindings/reset/tegra194-reset.h

## Purpose
Defines device-tree reset identifiers for NVIDIA Tegra194 reset IDs. These numeric constants are consumed by DTS reset specifiers and reset-controller drivers as a stable binding contract.

## Important APIs/data structures
The public API is 144 preprocessor constants. Main namespaces are `TEGRA194_RESET`; representative constants are `TEGRA194_RESET_ACTMON`, `TEGRA194_RESET_ADSP_ALL`, `TEGRA194_RESET_AFI`, `TEGRA194_RESET_CAN1`, `TEGRA194_RESET_CAN2`, `TEGRA194_RESET_DLA0`, `TEGRA194_RESET_DLA1`, `TEGRA194_RESET_DPAUX`, `TEGRA194_RESET_DPAUX1`, `TEGRA194_RESET_DPAUX2`, `TEGRA194_RESET_DPAUX3`, `TEGRA194_RESET_EQOS`, `TEGRA194_RESET_GPCDMA`, `TEGRA194_RESET_GPU`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated through `resets` and reset-controller provider cells in device trees; reset-controller drivers must keep their internal reset arrays aligned with these exported IDs.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
