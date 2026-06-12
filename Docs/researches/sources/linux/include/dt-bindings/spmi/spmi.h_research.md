# Research: sources/linux/include/dt-bindings/spmi/spmi.h

## Purpose
Defines generic SPMI device-tree constants for SPMI bus constants, primarily bus/controller addressing values used in SPMI node properties.

## Important APIs/data structures
The public API is 2 preprocessor constants. Main namespaces are `SPMI_USID`, `SPMI_GSID`; representative constants are `SPMI_USID`, `SPMI_GSID`. There are no C structs or callable functions.

## Control flow
There is no executable control flow. The constants are selected in DTS or included driver code, compiled into numeric cells, and interpreted by the matching subsystem driver at probe or configuration time.

## Dependencies
Self-contained preprocessor header with only include guards and macro definitions; no runtime library or kernel object dependency is introduced by including it.

## Integration points
Integrated by SPMI controller and peripheral nodes that need standard bus constants shared between DTS and drivers.

## Risks
The numeric assignments are part of the device-tree ABI. Renumbering, reusing, or deleting constants can break existing DTS blobs; adding values must preserve existing IDs and driver table alignment.

## Test/build signals
Build signals are successful preprocessing by DTS and C consumers, with undefined-macro errors catching missing includes or misspelled constants. Runtime signals are provider-driver probe success and correct hardware behavior when the referenced IDs are exercised.
