# Research: sources/linux/drivers/soundwire/mipi_disco.c

## Purpose
`mipi_disco.c` reads MIPI DisCo firmware properties for SoundWire masters and slaves. It converts fwnode/device properties into `sdw_master_prop`, `sdw_slave_prop`, `sdw_dp0_prop`, and `sdw_dpn_prop` structures consumed by bus configuration, stream setup, sysfs, and driver matching.

## Important APIs and Data Structures
- `sdw_master_read_prop()` reads master link properties such as revision, clock-stop support, frequencies/gears, frame defaults, dynamic frame, and error threshold.
- `sdw_slave_read_prop()` reads slave capabilities, DP0 properties, source/sink port lists, DPN properties, SDCA interrupt register list, and lane mapping.
- `sdw_slave_read_lane_mapping()` parses lane mapping strings into `prop->lane_maps`.
- Helper readers allocate variable-length arrays with devm allocation for frequencies, word lengths, channel lists, combinations, and lane lists.

## Control Flow
Master property reading locates a child node named `mipi-sdw-link-<id>-subproperties`, reads booleans and integer arrays, derives `max_clk_freq` from the supported list when absent, supports both clock-scale and clock-gear property names, and releases the child fwnode before returning.

Slave reading starts with top-level capabilities and port bitmasks, optionally reads DP0 subproperties, allocates arrays sized from the source and sink port masks, and then walks each set port bit. For each DPN it locates `mipi-sdw-dp-<n>-<source|sink>-subproperties`, reads word length, port type, grouping, channel, mode, buffer, packing, encoding, and lane fields, and releases the child node. Lane mapping then parses optional `mipi-sdw-lane-<n>-mapping` strings by converting the last character to a lane number.

## Dependencies
This file depends on Linux property/fwnode APIs, device-managed allocation, SoundWire core property structures, and MIPI DisCo naming conventions. It exports the master/slave property readers for master and slave drivers.

## Integration Points
- Intel auxiliary property reading calls `sdw_master_read_prop()` before applying Intel-specific overrides.
- Slave drivers or core probe paths use `sdw_slave_read_prop()` to populate sysfs and stream capability data.
- `stream.c` uses populated DPN properties for port validation, word length, port type, channel prepare behavior, and lane support.
- `sysfs_slave.c` displays many of the populated fields.

## Risks
- Several error paths after successful `device_get_named_child_node()` return directly without `fwnode_handle_put()`, which can leak fwnode references.
- `sdw_slave_read_prop()` ignores return values from `sdw_slave_read_dp0()` and `sdw_slave_read_dpn()`, so malformed port subnodes may not fail probe.
- Boolean helper treats missing property and read failure as false; firmware mistakes can silently change capability interpretation.
- Lane mapping parses only the last character as a decimal digit, which does not represent peripheral-link letters described in the comment.
- Zero source or sink ports still allocate zero-length devm arrays; caller expectations must tolerate that.

## Test and Build Signals
Tests should instantiate firmware nodes with complete and incomplete MIPI DisCo properties, verify derived master max frequency, both clock-scale and clock-gear parsing, DP0 visibility, DPN arrays for source/sink masks, and lane map parsing. Build signal is successful export of `sdw_master_read_prop()`, `sdw_slave_read_prop()`, and `sdw_slave_read_lane_mapping()` to master/slave code.
