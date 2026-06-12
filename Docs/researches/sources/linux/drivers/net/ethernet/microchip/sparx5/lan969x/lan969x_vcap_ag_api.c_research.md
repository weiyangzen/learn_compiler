# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_vcap_ag_api.c

## Purpose
This generated file describes LAN969x VCAP key fields, action fields, field sets, typegroups, names, VCAP instances, and statistics to the shared VCAP API. It is data-heavy metadata rather than handwritten control logic.

## Important APIs/Data Structures
- Keyfield arrays define layouts for IS0, IS2, ES0, and ES2 keysets such as 7-tuple, 5-tuple IPv4, MAC/ETYPE, ARP, IPv4 TCP/UDP, IPv4 other, IPv6 standard, and ES0 ISDX.
- Actionfield arrays define IS0 classification/full/reduced actions, IS2 base actions, ES0 actions, and ES2 base actions.
- `vcap_set` arrays and maps connect VCAP key/action set IDs to the relevant field arrays and sizes.
- Typegroup arrays describe packing markers for X12, X6, X3, X2, and X1 key/action widths.
- Name arrays provide string names for keysets, actionsets, keyfields, and actionfields.
- `lan969x_vcaps[]` and `lan969x_vcap_stats` are the exported metadata consumed by common VCAP initialization.

## Control Flow
There is no algorithmic control flow. The VCAP API indexes the static metadata when validating rules, encoding key/action streams, decoding hardware entries, printing debugfs information, and maintaining statistics.

## Dependencies
- VCAP core type definitions and enum values included through `lan969x.h` and common VCAP headers.
- `lan969x_vcap_impl.c` supplies instance configuration that must match the metadata defined here.
- Common Sparx5 VCAP implementation expects `lan969x_vcaps[]` and `lan969x_vcap_stats` to describe all supported LAN969x blocks.

## Integration Points
- `lan969x.c` exposes this file through `lan969x_consts.vcaps` and `lan969x_consts.vcap_stats`.
- Shared rule offload code relies on this metadata for tc flower and other VCAP users.
- VCAP debugfs uses the name and field arrays to render human-readable hardware entries.

## Risks
- The file is generated; manual edits can desynchronize metadata from hardware and from generated enum definitions.
- Field offset/width mistakes are severe because they encode directly into hardware streams and can produce silent rule mismatches.
- Instance coverage must stay aligned with `lan969x_vcap_inst_cfg[]`; missing ES/IS blocks or wrong widths can make rule validation or programming fail.
- Because most content is static data, build success does not prove semantic correctness.

## Test/Build Signals
- Compile and link with `CONFIG_LAN969X_SWITCH` to verify exported symbols and enum indexes.
- VCAP debugfs dumps should show expected key/action names and layouts.
- Runtime tc flower tests should cover IS0, IS2, ES0, and ES2 keysets, including IPv4, IPv6, ARP, MAC/ETYPE, and egress actions.
- Hardware rule hit counters are important semantic validation for generated offsets and typegroups.
