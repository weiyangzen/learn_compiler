# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_devcmd.h

## Purpose
This header defines the Cisco vNIC firmware command ABI: command encoding, command IDs, status/error codes, notify/FW-info/provision/filter structures, devcmd1/devcmd2 register formats, and overlay/feature enums.

## Important APIs/Data Structures
- `_CMDC*` macros encode direction, flags, vNIC type, and command number; `_CMD_*` macros decode them.
- `enum vnic_devcmd_cmd` lists lifecycle, stats, filter, VLAN, RSS, reset, notify, provisioning, devcmd2, overlay, and extended CQ commands.
- `struct vnic_devcmd`, `struct vnic_devcmd2`, and `struct devcmd2_result` define command transports.
- `struct vnic_devcmd_notify`, `struct vnic_devcmd_fw_info`, `struct filter*`, and `struct vnic_devcmd_provinfo` define firmware payloads.

## Control Flow
This header has no executable flow, but its command flags determine whether `vnic_dev.c` writes args, reads results, or returns immediately for NOWAIT commands. Capability queries reuse command IDs to discover support and feature masks.

## Dependencies
Uses Linux integer types and bit macros through including files. The firmware and driver must agree exactly on packed layouts, command numbers, status bits, and error codes.

## Integration Points
Consumed by `vnic_dev.c` command wrappers and ENIC setup code such as VLAN, RSS, NIC config, overlay offload, classifier, and extended CQ negotiation.

## Risks
This is a firmware ABI header; renumbering commands, changing direction flags, or altering struct layout would break device communication. Some commands share numbers for old/new variants, so compatibility behavior must be preserved.

## Test/Build Signals
Compile-time users validate symbols. Runtime command success, fallback paths for unknown commands, and capability checks are the main validation signals.
