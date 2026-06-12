# Research: sources/linux/include/dt-bindings/thermal/tegra124-soctherm.h

## Purpose
Defines device-tree thermal binding constants for Tegra124 SOCTHERM sensor IDs. These IDs and mode values connect thermal-zone descriptions to SoC or sensor driver tables.

## Important APIs/data structures
The public API is 9 preprocessor constants. Main namespaces are `TEGRA124_SOCTHERM`, `TEGRA_SOCTHERM`; representative constants are `TEGRA124_SOCTHERM_SENSOR_CPU`, `TEGRA124_SOCTHERM_SENSOR_MEM`, `TEGRA124_SOCTHERM_SENSOR_GPU`, `TEGRA124_SOCTHERM_SENSOR_PLLX`, `TEGRA124_SOCTHERM_SENSOR_NUM`, `TEGRA_SOCTHERM_THROT_LEVEL_NONE`, `TEGRA_SOCTHERM_THROT_LEVEL_LOW`, `TEGRA_SOCTHERM_THROT_LEVEL_MED`, `TEGRA_SOCTHERM_THROT_LEVEL_HIGH`. There are no C structs or callable functions.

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
