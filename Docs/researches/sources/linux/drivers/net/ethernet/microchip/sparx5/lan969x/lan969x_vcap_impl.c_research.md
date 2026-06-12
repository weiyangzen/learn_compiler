# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x_vcap_impl.c

## Purpose
This file provides LAN969x VCAP instance configuration for the common Sparx5 VCAP implementation. It defines which VCAP blocks exist, their target instances, lookup counts, chain-id ranges, table sizes, block widths, ingress/egress direction, and sticky-width metadata.

## Important APIs/Data Structures
- `lan969x_vcap_inst_cfg[]` is exported and consumed through `lan969x_consts.vcaps_cfg`.
- Entries cover ES0, ES2, IS0, and IS2.
- Each `struct sparx5_vcap_inst` entry includes VCAP type, target instance, number of lookups, first/last chain ids, entry count, ingress flag, port key selector availability, number of default rules, and block information.
- `blocks[]` entries describe table width and sticky-width properties for the common VCAP code.

## Control Flow
The file contains static data only. During common Sparx5 VCAP initialization, the driver iterates this configuration, allocates admins, initializes table ranges, and maps chain ids and hardware instances according to these entries.

## Dependencies
- `lan969x.h` for common Sparx5 VCAP structures and chain-id constants.
- Generated LAN969x VCAP metadata in `lan969x_vcap_ag_api.c` must describe compatible VCAP types and field sets.
- Common Sparx5 VCAP implementation expects the exported symbol name and array layout.

## Integration Points
- `lan969x.c` assigns `lan969x_vcap_inst_cfg` into `lan969x_consts`.
- VCAP rule offload paths depend on these chain-id ranges to route rules to the correct hardware table.
- Debugfs and default-rule setup use counts and lookup metadata from this configuration.

## Risks
- Wrong count or width values can corrupt VCAP range initialization or cause rule placement outside valid hardware space.
- Incorrect chain-id ranges make tc chain routing fail or program rules into the wrong stage.
- Port key selector flags and default-rule counts must match common VCAP expectations for LAN969x.
- Because this is pure configuration, semantic errors may only appear under specific rule offload scenarios.

## Test/Build Signals
- Build with `CONFIG_LAN969X_SWITCH` verifies the exported configuration links into `lan969x.c`.
- Runtime tests should initialize VCAP, dump admins through debugfs, and install rules in every configured chain range.
- Rule capacity and movement tests should exercise the configured entry counts for each VCAP block.
