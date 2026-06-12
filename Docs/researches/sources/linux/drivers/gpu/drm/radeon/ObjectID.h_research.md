# Research: sources/linux/drivers/gpu/drm/radeon/ObjectID.h

## Purpose
This header defines Radeon/ATOM BIOS graphics object IDs, object type masks, enum IDs, connector IDs, encoder IDs, router IDs, generic object IDs, and composed object constants shared with BIOS tables.

## Important APIs/data structures
- Object type constants cover GPU, encoder, connector, router, display path, and generic objects.
- Encoder object IDs describe internal and external encoders such as LVDS, TMDS, DAC, SDVO, HDMI, DP, UNIPHY, and VCE.
- Connector object IDs describe DVI, VGA, composite, S-video, HDMI, LVDS, DisplayPort, eDP, MXM, and related connectors.
- Bit masks and shifts define the packed object ID layout: object ID, enum ID, object type, and reserved bits.
- `CONSTRUCTOBJECTFAMILYID()` composes object family identifiers.
- Large macro sets define concrete encoder, connector, router, and generic enum IDs.

## Control flow
There is no executable control flow. Compile-time macros encode and decode ATOM BIOS object identifiers used by Radeon display parsing code.

## Dependencies
The header depends on consumers including suitable integer and BIOS parsing context. It conditionally uses `#pragma pack(1)` on `_X86_`, matching BIOS layout assumptions.

## Integration points
The Radeon driver uses these constants when interpreting ATOM object tables and connecting BIOS-described encoders/connectors to DRM display objects. The file is a shared vocabulary between firmware tables and driver logic.

## Risks
Object IDs are ABI-like firmware constants. Changing values or masks would break BIOS table interpretation. Some aliases share values, such as ALMOND and NUTMEG object IDs, so consumers must use context. Typographic irregularities, including comments and legacy names, should be preserved unless the BIOS contract is fully understood.

## Test/build signals
Build success only verifies macro syntax. Runtime confidence comes from correct connector and encoder discovery on Radeon boards with varied BIOS object tables.
