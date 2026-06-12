# Research: sources/linux/include/dt-bindings/thermal/mediatek,lvts-thermal.h

## Purpose
Defines device-tree thermal binding constants for MediaTek LVTS thermal sensor IDs. These IDs and mode values connect thermal-zone descriptions to SoC or sensor driver tables.

## Important APIs/data structures
The public API is 91 preprocessor constants. Main namespaces are `MT8196_MCU`, `MT8195_AP`, `MT8192_AP`, `MT8188_AP`, `MT8195_MCU`; representative constants are `MT7987_CPU`, `MT7987_ETH2P5G`, `MT7988_CPU_0`, `MT7988_CPU_1`, `MT7988_ETH2P5G_0`, `MT7988_ETH2P5G_1`, `MT7988_TOPS_0`, `MT7988_TOPS_1`, `MT7988_ETHWARP_0`, `MT7988_ETHWARP_1`, `MT8186_LITTLE_CPU0`, `MT8186_LITTLE_CPU1`, `MT8186_LITTLE_CPU2`, `MT8186_CAM`. There are no C structs or callable functions.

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
