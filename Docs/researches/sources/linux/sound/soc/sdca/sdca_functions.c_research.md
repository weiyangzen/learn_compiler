# Research: sources/linux/sound/soc/sdca/sdca_functions.c

## Purpose
This file is the SDCA DisCo parser and lookup library. It discovers function descriptors from ACPI, parses per-function fwnode properties into entities, controls, ranges, clusters, connections, HID metadata, FDL file sets, and provides lookup helpers used by regmap and ASoC generation code.

## Important APIs/Data Structures
Exported APIs include `sdca_lookup_functions()`, `sdca_parse_function()`, `sdca_find_terminal_name()`, `sdca_selector_find_control()`, `sdca_control_find_range()`, `sdca_selector_find_range()`, and `sdca_id_find_cluster()`. The parser fills `sdca_function_data`, `sdca_entity`, `sdca_control`, `sdca_control_range`, `sdca_cluster`, `sdca_ge_mode`, HID entity data, and FDL sets.

## Control Flow
`sdca_lookup_functions()` iterates ACPI children, reads each child address, gets function type from Entity 0 control 0x5 DisCo constant, applies old-revision type patching unless quirked, maps type to an auxiliary-device name, and stores short descriptors in `sdw->sdca_data`. `sdca_parse_function()` reads busy/reset delays, initialization table, entities, connections, clusters, and file sets. Entity parsing first reads labels/types and type-specific properties, then controls. A second pass resolves input pins, terminal clock connections, PDE managed lists, and GE group ownership. Cluster parsing reads channel count and per-channel purpose/relationship. File-set parsing builds FDL vendor/file/offset lists and attaches SWFT data from the SoundWire device.

## Dependencies
The parser depends on ACPI/fwnode property APIs, SDCA constants and structs, SoundWire slave metadata, HID helper `sdca_add_hid_device()`, and device quirk matching from `sdca_device.c`.

## Integration Points
`sdca_class_function.c` calls `sdca_parse_function()` before creating function regmaps and components. `sdca_regmap.c` uses parsed controls for access policy and defaults. `sdca_asoc.c` uses entities, ranges, connections, and clusters to generate ASoC topology. `sdca_fdl.c`, `sdca_hid.c`, and `sdca_jack.c` depend on parsed XU/HIDE/GE controls and ranges.

## Risks
The parser is strict about property sizes and missing subnodes; malformed firmware descriptions can abort function probe. Label lookup permits prefix matching after exact matching, which may be ambiguous. Function type patching depends on interface revision and quirks. HID device creation occurs during parse if HID descriptors are present, so parse failure after that point may leave side effects to devm/lifetime handling.

## Test/Build Signals
Build requires SDCA public headers and ACPI. Runtime validation should include old and new interface revisions, functions with Entity 0 controls, missing optional lists, invalid control ranges, GE affected-control blobs, PDE delay tables, HID descriptor parsing, cluster channel lists, and FDL file-set lists.
