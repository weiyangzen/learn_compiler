# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ObjectID.h

## Purpose
`ObjectID.h` defines AtomBIOS-compatible graphics object identifiers for GPUs, encoders, connectors, routers, and generic objects. It provides the bit layout and macro constants used by display-related code to interpret BIOS object tables.

## Important APIs/Data Structures
- Object type constants include `GRAPH_OBJECT_TYPE_GPU`, `GRAPH_OBJECT_TYPE_ENCODER`, `GRAPH_OBJECT_TYPE_CONNECTOR`, `GRAPH_OBJECT_TYPE_ROUTER`, `GRAPH_OBJECT_TYPE_DISPLAY_PATH`, and `GRAPH_OBJECT_TYPE_GENERIC`.
- Object ID constants enumerate encoder and connector hardware, such as internal LVDS/TMDS/DAC/UNIPHY encoders and DVI/HDMI/DP/eDP/USB-C connectors.
- Bit layout masks and shifts are `OBJECT_ID_MASK`, `ENUM_ID_MASK`, `OBJECT_TYPE_MASK`, `OBJECT_ID_SHIFT`, `ENUM_ID_SHIFT`, and `OBJECT_TYPE_SHIFT`.
- `CONSTRUCTOBJECTFAMILYID(type, id)` builds the type-and-id portion of a BIOS object ID.
- `_ENUM_IDn` macros encode type, enum instance, and object ID into one 16-bit-compatible value.

## Control Flow
This is a declarative header with no runtime control flow. Consumers include it and compare or construct encoded IDs from the constant set. The macros build values by shifting the object type into bits 12-14, enum ID into bits 8-10, and object ID into bits 0-7.

## Dependencies
The header is mostly standalone. It conditionally applies `#pragma pack(1)` when `_X86_` is defined, matching legacy BIOS table packing expectations. The values themselves are a dependency of BIOS parsing and display connector/encoder setup code outside this file.

## Integration Points
The integration boundary is AtomBIOS and display discovery: parsed object table entries can be matched to these constants to determine connector types, encoder instances, routing objects, and capability table IDs. The constants must remain stable because they are shared with firmware tables.

## Risks
- Changing numeric values would break BIOS compatibility.
- Duplicate historical values exist, such as `ENCODER_OBJECT_ID_ALMOND` and `ENCODER_OBJECT_ID_NUTMEG`, so consumers must account for aliases.
- Some entries are marked deleted or legacy; reusing values without firmware knowledge would be unsafe.
- The file uses macros rather than typed enums, so invalid combinations are not compile-time constrained.

## Test/Build Signals
The direct build signal is successful compilation of display and AtomBIOS users. Functional signals are correct connector detection, encoder routing, hotplug behavior, and BIOS object table parsing on hardware with varied DVI, HDMI, DP, eDP, LVDS, and MXM layouts.
