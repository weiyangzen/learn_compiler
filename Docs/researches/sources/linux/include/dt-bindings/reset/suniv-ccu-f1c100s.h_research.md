# Research: sources/linux/include/dt-bindings/reset/suniv-ccu-f1c100s.h

## Purpose
Defines device-tree reset identifiers for Allwinner F1C100s/F1C200s CCU reset lines. These numeric constants are consumed by DTS reset specifiers and reset-controller drivers as a stable binding contract.

## Important APIs/data structures
The public API is 27 preprocessor constants. Main namespaces are `RST_BUS`, `RST_USB`; representative constants are `RST_USB_PHY0`, `RST_BUS_DMA`, `RST_BUS_MMC0`, `RST_BUS_MMC1`, `RST_BUS_DRAM`, `RST_BUS_SPI0`, `RST_BUS_SPI1`, `RST_BUS_OTG`, `RST_BUS_VE`, `RST_BUS_LCD`, `RST_BUS_DEINTERLACE`, `RST_BUS_CSI`, `RST_BUS_TVD`, `RST_BUS_TVE`. There are no C structs or callable functions.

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
