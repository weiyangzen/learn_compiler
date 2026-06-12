# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser_common.c

## Purpose

`bios_parser_common.c` provides shared conversion from packed BIOS object IDs to DC graphics object IDs. Both the legacy parser and atomfirmware parser use it to normalize BIOS GPU, encoder, connector, router, and generic object identifiers into `struct graphics_object_id`.

## Important APIs/Data Structures

The exported API is `object_id_from_bios_object_id(uint32_t bios_object_id)`. It returns a `graphics_object_id` populated through `dal_graphics_object_id_init(id, enum_id, type)`.

Internal helpers decode specific fields: `object_type_from_bios_object_id`, `enum_id_from_bios_object_id`, `gpu_id_from_bios_object_id`, `encoder_id_from_bios_object_id`, `connector_id_from_bios_object_id`, `generic_id_from_bios_object_id`, and `id_from_bios_object_id`. The mappings use masks and shifts from object ID definitions and map ATOM object constants to DC enums such as `ENCODER_ID_INTERNAL_UNIPHY`, `CONNECTOR_ID_DISPLAY_PORT`, and `CONNECTOR_ID_USBC`.

## Control Flow

The conversion flow extracts object type and enum ID from the packed BIOS value, then dispatches by object type to choose the correct ID namespace. GPU IDs are returned directly. Encoder IDs and connector IDs go through large switch statements. Generic IDs map known generic object values, and unsupported values return unknown IDs. The final API combines the decoded type, enum, and type-specific ID.

## Dependencies

The file includes `bios_parser_common.h` and `include/grph_object_ctrl_defs.h`. It depends on object ID constants from `ObjectID.h` via the header and on DC object ID enums and constructors from graphics object control definitions.

## Integration Points

This file is used by both BIOS parser implementations whenever they read an object ID from a BIOS table. It is especially important for connector enumeration, display path source lookup, integrated external display path parsing, board layout records, and device connector mapping.

## Risks

The mapping is only as complete as the switch tables. Unknown or newly introduced BIOS object IDs become `*_UNKNOWN` and may trigger `ASSERT(0)` in encoder or connector mapping. That is appropriate for unsupported IDs but can cause discovery failures on new hardware if the table is not updated. Because both parser generations share this function, a bad mapping affects legacy and modern BIOS paths.

## Test/Build Signals

Build verifies that all referenced BIOS constants and DC enums exist. Unit-style tests can feed representative packed BIOS object IDs for GPU, known encoders, known connectors, generic objects, and unknown values, then assert the resulting `graphics_object_id` fields. Integration signals include correct connector IDs from both `bios_parser.c` and `bios_parser2.c`.
