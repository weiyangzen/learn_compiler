# Research: sources/linux/include/dt-bindings/thermal/tegra234-bpmp-thermal.h

## Purpose
Defines device-tree thermal binding constants for Tegra234 BPMP thermal zone IDs. These IDs and mode values connect thermal-zone descriptions to SoC or sensor driver tables.

## Important APIs/data structures
The public API is 9 preprocessor constants. Main namespaces are `TEGRA234_BPMP`; representative constants are `TEGRA234_BPMP_THERMAL_ZONE_CPU`, `TEGRA234_BPMP_THERMAL_ZONE_GPU`, `TEGRA234_BPMP_THERMAL_ZONE_CV0`, `TEGRA234_BPMP_THERMAL_ZONE_CV1`, `TEGRA234_BPMP_THERMAL_ZONE_CV2`, `TEGRA234_BPMP_THERMAL_ZONE_SOC0`, `TEGRA234_BPMP_THERMAL_ZONE_SOC1`, `TEGRA234_BPMP_THERMAL_ZONE_SOC2`, `TEGRA234_BPMP_THERMAL_ZONE_TJ_MAX`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated through thermal-zone sensor phandles, trip attributes, and SoC thermal drivers that convert binding IDs into hardware channel indexes.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
