# Research: sources/linux/include/dt-bindings/reset/sunplus,sp7021-reset.h

## Purpose
Defines device-tree reset identifiers for Sunplus SP7021 reset controller IDs. These numeric constants are consumed by DTS reset specifiers and reset-controller drivers as a stable binding contract.

## Important APIs/data structures
The public API is 77 preprocessor constants. Main namespaces are `RST_SPI`, `RST_STC`, `RST_CARD`, `RST_RBUS`, `RST_SYSTEM`; representative constants are `RST_SYSTEM`, `RST_RTC`, `RST_IOCTL`, `RST_IOP`, `RST_OTPRX`, `RST_NOC`, `RST_BR`, `RST_RBUS_L00`, `RST_SPIFL`, `RST_SDCTRL0`, `RST_PERI0`, `RST_A926`, `RST_UMCTL2`, `RST_PERI1`. There are no C structs or callable functions.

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
