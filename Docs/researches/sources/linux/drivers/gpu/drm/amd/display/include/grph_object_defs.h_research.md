# Research: sources/linux/drivers/gpu/drm/amd/display/include/grph_object_defs.h

## Purpose
Defines common graphics object metadata that is shared across AMD display components, including HPD/DDC IDs, transmitter IDs, sync sources, connector dimensions, and board layout records.

## Important APIs/data structures
Key enums are `hpd_source_id`, `channel_id`, `transmitter`, `sync_source`, `tx_ffe_id`, and `connector_layout_type`. Structures describe connector layout, slot layout, and board layout. Constants define maximum connectors per slot, board slots, invalid connector index, and physical connector sizes.

## Control flow
This file is data-only. Inline-like behavior is limited to the `DECODE_CHANNEL_ID` macro, which maps DDC channel IDs to string literals.

## Dependencies
Includes `grph_object_id.h` for `struct graphics_object_id` and related object ID enums.

## Integration points
Used by board layout parsing, GPIO sync-source reporting, link/connector discovery, BIOS parser records, and hardware transmitter selection. `sync_source` values tie controller, GSL, HPD, and generic IO sources together.

## Risks
Hardware translations are encoded directly in enum ordering. Changing transmitter, HPD, DDC, or sync source values can desynchronize BIOS mappings and register programming. Board layout arrays are fixed size and require bounds checks by producers.

## Test/build signals
Compile signals come from consumers using enum names and layout structures. Runtime validation should compare parsed board layouts, DDC channel strings, HPD source IDs, and transmitter selections against known BIOS tables.
