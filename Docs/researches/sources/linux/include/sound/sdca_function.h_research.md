# Research: sources/linux/include/sound/sdca_function.h

## Purpose
This header is the central public data model for MIPI SDCA audio functions. It defines SDCA function, entity, control, terminal, channel, cluster, and file-download descriptors, plus helpers for parsing a SoundWire SDCA function into those structures.

## Important APIs and Data Structures
Important constants bound parser output sizes, including `SDCA_MAX_ENTITY_COUNT`, `SDCA_MAX_CLUSTER_COUNT`, `SDCA_MAX_CHANNEL_COUNT`, `SDCA_MAX_DELAY_COUNT`, and `SDCA_MAX_AFFECTED_COUNT`. Major enums describe function types, control selectors, UMP ownership/mode, access modes and layers, terminal and connector types, entity types, power states, clock types, channel purposes, and channel relationships. `struct sdca_control_range`, `struct sdca_control`, `struct sdca_entity`, `struct sdca_cluster`, `struct sdca_fdl_data`, and `struct sdca_function_data` are the main parsed representations. APIs include `sdca_parse_function()`, `sdca_find_terminal_name()`, selector/range lookup helpers, cluster lookup, and inline `sdca_range()`/`sdca_range_search()`.

## Control Flow
Callers provide a device, SoundWire slave, SDCA function descriptor, and storage for `struct sdca_function_data` to `sdca_parse_function()`. Parsed entities then expose typed unions for terminal, clock, power-domain, group, HID, and extension-unit details. Control users locate controls and range tables by selector, column count, and row count; channel users locate clusters by ID; terminal users can map terminal types to user-facing names.

## Dependencies
The header depends on Linux bit and type helpers, HID definitions, SoundWire-facing forward declarations, ACPI SWFT data for FDL, and SDCA function descriptors defined elsewhere. It is designed to be consumed by SDCA codec, HID, jack, regmap, interrupt, and UMP helpers.

## Integration Points
This is the shared contract that lets SDCA implementation code translate specification-defined descriptors into ASoC controls, SoundWire routing, HID entities, jack reporting, regmap metadata, and firmware/file-download state. `SDCA_CTL_TYPE()` and `SDCA_CTL_TYPE_S()` provide stable combined entity/control IDs for code that needs to classify controls.

## Risks
Range helpers assume valid row, column, and backing-data bounds; bad parser data can become out-of-bounds access. Many arrays are dynamically allocated and limited by sanity constants, so parser code must reject descriptor counts that exceed those limits. The header mirrors SDCA specification values, so changing enum constants or labels can break hardware interpretation and user-visible control naming.

## Test and Build Signals
Build signals include SDCA users compiling against all enum and struct definitions, especially HID-enabled and non-HID paths. Runtime signals include successful parsing of SDCA functions, correct control/range lookup, terminal names matching expected jacks or dataports, no parser overrun reports, and valid SoundWire/ASoC device creation from parsed `sdca_function_data`.
