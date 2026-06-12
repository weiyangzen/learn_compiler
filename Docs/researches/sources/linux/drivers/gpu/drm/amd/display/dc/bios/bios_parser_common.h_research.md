# Research: sources/linux/drivers/gpu/drm/amd/display/dc/bios/bios_parser_common.h

## Purpose

`bios_parser_common.h` exposes the shared BIOS-object-ID conversion helper used by both parser implementations. It is the narrow public surface for `bios_parser_common.c`.

## Important APIs/Data Structures

The declared API is `struct graphics_object_id object_id_from_bios_object_id(uint32_t bios_object_id);`. The header includes `dm_services.h` and `ObjectID.h`, making the BIOS object ID constants and basic service types available to consumers.

## Control Flow

There is no executable control flow in the header. Including files call the conversion function when translating BIOS table object IDs into DC-facing object IDs.

## Dependencies

The header depends on `dm_services.h` and `ObjectID.h`. It also assumes `struct graphics_object_id` is visible through the include chain used by parser files; the concrete conversion implementation includes graphics object control definitions.

## Integration Points

`bios_parser.c` and `bios_parser2.c` include this header and use the function in connector discovery, object path traversal, device tag handling, integrated-info parsing, and board layout parsing. Any other parser-like code can reuse the same conversion without duplicating switch mappings.

## Risks

The header is small but only declares conversion in one direction. Callers needing reverse conversion must implement or find another helper. If include order changes and `struct graphics_object_id` is not declared, this header could become less portable, although current users include it in a context where the type is available.

## Test/Build Signals

Successful compilation of both parser C files verifies the declaration is visible and type-compatible. Linkage against `bios_parser_common.c` verifies that the single exported helper is defined.
