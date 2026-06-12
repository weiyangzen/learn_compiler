# Research: sources/linux/include/dt-bindings/sound/fsl-imx-audmux.h

## Purpose
Defines device-tree audio binding constants for Freescale i.MX AUDMUX port-control encodings. The constants encode codec options, DAI IDs, routing selectors, clock roles, or hardware modes used by sound-card and codec nodes.

## Important APIs/data structures
The public API is 46 preprocessor constants. Main namespaces are `IMX_AUDMUX`, `MX31_AUDMUX`, `MX51_AUDMUX`, `MX27_AUDMUX`; representative constants are `MX27_AUDMUX_HPCR1_SSI0`, `MX27_AUDMUX_HPCR2_SSI1`, `MX27_AUDMUX_HPCR3_SSI_PINS_4`, `MX27_AUDMUX_PPCR1_SSI_PINS_1`, `MX27_AUDMUX_PPCR2_SSI_PINS_2`, `MX27_AUDMUX_PPCR3_SSI_PINS_3`, `MX31_AUDMUX_PORT1_SSI0`, `MX31_AUDMUX_PORT2_SSI1`, `MX31_AUDMUX_PORT3_SSI_PINS_3`, `MX31_AUDMUX_PORT4_SSI_PINS_4`, `MX31_AUDMUX_PORT5_SSI_PINS_5`, `MX31_AUDMUX_PORT6_SSI_PINS_6`, `MX31_AUDMUX_PORT7_SSI_PINS_7`, `MX51_AUDMUX_PORT1_SSI0`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated through codec, DAI, and sound-card device-tree properties. ALSA SoC drivers use the constants to map declarative hardware descriptions to register fields or DAI indexes.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
