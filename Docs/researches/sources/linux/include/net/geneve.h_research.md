# Research: sources/linux/include/net/geneve.h

## Purpose
Defines Geneve tunnel header layouts, option layout, default UDP port, and helpers for identifying or creating Geneve devices.

## Important APIs/Data Structures
`struct genevehdr` models the Geneve base header with version, option length, OAM and critical flags, protocol type, VNI, and variable options. `struct geneve_opt` models individual options with class, type, critical bit convention, length, and data. `GENEVE_UDP_PORT` is 6081, and `GENEVE_CRIT_OPT_TYPE` identifies critical option type encoding.

## Control Flow
The inline `netif_is_geneve()` checks a net_device's rtnl link kind. Under `CONFIG_INET`, `geneve_dev_create_fb()` creates a fallback Geneve device with a destination UDP port.

## Dependencies
Depends on UDP tunnel definitions and net_device link operations.

## Integration Points
Used by Geneve tunnel devices, UDP tunnel code, tc/tunnel offloads, and device-type checks in networking paths that need special tunnel handling.

## Risks
Bitfield layout is endian-sensitive, so header access must respect the compile-time byte order branches. Option length is expressed in Geneve units, not arbitrary bytes. Critical option handling must be consistent with tunnel parser and offload support.

## Test/Build Signals
Build signals include Geneve and IPv4 tunnel support. Runtime signals include correct default port behavior, VNI/protocol parsing, option length handling, device kind detection, and fallback device creation.
