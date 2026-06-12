# Research: sources/linux/include/dt-bindings/arm/mhuv3-dt.h

## Purpose
Defines device-tree constants for ARM MHUv3 extension/channel types.

## Important APIs/Data Structures
Macros `DBE_EXT`, `FCE_EXT`, and `FE_EXT` assign IDs 0, 1, and 2.

## Control Flow
Device-tree files include this header and place one of these constants in binding properties; MHUv3 drivers consume the resulting numeric type.

## Dependencies
Self-contained binding header with GPL/BSD dual license.

## Integration Points
Integrates MHUv3 DT descriptions with driver-side type decoding.

## Risks
The small integer namespace is ABI. Adding types must avoid changing existing values.

## Test/Build Signals
Build signals are successful DTS inclusion. Runtime signals include the MHUv3 driver selecting the expected extension behavior from the DT value.
