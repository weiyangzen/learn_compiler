# Research: sources/linux/include/linux/if_hsr.h

## Purpose
This header defines kernel interfaces and frame-tag layout for HSR and PRP high-availability Ethernet protocols. It lets generic networking and drivers query HSR master/port relationships without depending on HSR internals.

## Important APIs/Data Structures
`enum hsr_version` distinguishes HSR v0, HSR v1, and PRP v1. `enum hsr_port_type` names slave A/B, interlink, master, and sentinel values. `struct hsr_tag` is the packed on-wire HSR tag containing path/LSDU size, sequence number, and encapsulated protocol. `HSR_HLEN` is the tag size. Exported APIs query master status, protocol version, port netdevice, and port type.

## Control Flow
When `CONFIG_HSR` is enabled, callers invoke the exported functions. Otherwise inline stubs return false, `-EINVAL`, or an error pointer, preserving buildability for non-HSR kernels.

## Dependencies
It depends on Linux fixed-width types and forward-declares `struct net_device`.

## Integration Points
HSR/PRP drivers, bridge/switchdev paths, and netdevice feature code use these declarations to identify redundant-network devices and parse HSR tags.

## Risks
Consumers must handle disabled stubs and error pointers. On-wire tag fields are packed and big-endian, so alignment and byte-order handling matter in frame parsing.

## Test/Build Signals
Signals include HSR-enabled and disabled builds, sequence/tag parsing tests, redundant port failover tests, and static analysis for error-pointer handling.
