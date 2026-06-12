# Research: sources/linux/include/uapi/linux/hsr_netlink.h

## Purpose
This header defines netlink attributes and commands for HSR/PRP redundant Ethernet interfaces. It provides the identifiers used to create, inspect, and manage HSR nodes through netlink.

## Important APIs and Data Structures
The first enum defines `HSR_A_*` attributes such as node address, ifindex, sequence number, supervision address, multicast spec, protocol version, and PRP supervision data. The command enum defines `HSR_C_*` command identifiers and `HSR_C_MAX`.

## Control Flow
User space sends netlink messages with HSR command IDs and attributes. The kernel replies or performs operations using the same attribute IDs, typically in link creation or node-table inspection workflows.

## Dependencies
The header is self-contained and intended for use with netlink headers included elsewhere.

## Integration Points
It integrates with HSR/PRP network drivers and iproute2-style tooling that configures redundant Ethernet interfaces.

## Risks
Attribute interpretation is command-dependent. Tools must handle unknown attributes and protocol-version differences, especially between HSR and PRP supervision data.

## Test and Build Signals
Build signals include netlink tooling compilation. Runtime signals include successful HSR/PRP link setup, node table dumps with expected attributes, and version-specific supervision address handling.
