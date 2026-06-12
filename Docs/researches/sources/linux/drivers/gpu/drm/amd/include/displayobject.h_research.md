# Research: sources/linux/drivers/gpu/drm/amd/include/displayobject.h

## Purpose

This header defines SoC15 display object identifiers shared with BIOS/firmware tables. It encodes GPU, encoder, and connector objects into compact bitfields used to identify display topology components.

## Important APIs/Data Structures

- `enum display_object_type` defines object categories: none, GPU, encoder, and connector.
- `enum encoder_object_type` defines internal UNIPHY encoder object IDs.
- `enum connector_object_type` defines connector IDs such as DVI-D, HDMI type A, LVDS, DisplayPort, eDP, and OPM.
- `enum object_enum_id` defines instance ordinals `OBJECT_ENUM_ID1` through `OBJECT_ENUM_ID6`.
- `enum object_id_bit` defines masks and shifts for object ID, enum ID, and object type fields.
- Composite enums such as `GPU_ENUM_ID1`, `ENCODER_INTERNAL_UNIPHY*_ENUM_ID*`, and `CONNECTOR_*_ENUM_ID*` prebuild encoded object identifiers.

## Control Flow

There is no executable code. Consumers encode or decode object IDs by applying the masks and shifts, or compare against the predefined composite constants.

## Dependencies

The header has no includes. On `_X86_` builds it applies one-byte packing pragmas, although the file currently defines enums rather than packed structs.

## Integration Points

Display BIOS parsing, connector enumeration, encoder routing, and display manager code can use these values to match firmware object records to driver objects. The OPM connector constants document MXM display mappings for DP and LVDS routes.

## Risks

The encoded constants are shared ABI with BIOS, so changing object IDs, shifts, or composite values would break firmware table interpretation. The enum names contain historical spelling (`objet`) and must be referenced as written. Connector coverage is limited to the listed SoC15-era object types.

## Test/Build Signals

Build signal: display code should compile with these enum constants and masks. Static signal: composite IDs should decode into the expected object type, enum ID, and low object ID. Runtime signal: BIOS connector and encoder records should map to the expected DRM connectors and encoders.
