# Research: sources/linux/tools/include/uapi/linux/neighbour.h

## Purpose

`neighbour.h` defines rtnetlink neighbor table ABI structures, neighbor attributes, state flags, cache information, table statistics, configuration attributes, and next-hop exception attributes.

## Important APIs and Data Structures

Important structures include `ndmsg`, `nda_cacheinfo`, `ndt_stats`, `ndtmsg`, and `ndt_config`. Attribute enums include `NDA_*`, `NDTPA_*`, `NDTA_*`, and `NFEA_*`. Flags include neighbor flags `NTF_*`, extended flags such as `NTF_EXT_MANAGED`, and neighbor states `NUD_INCOMPLETE`, `NUD_REACHABLE`, `NUD_STALE`, `NUD_DELAY`, `NUD_PROBE`, `NUD_FAILED`, `NUD_NOARP`, and `NUD_PERMANENT`.

## Control Flow

Rtnetlink neighbor messages carry an `ndmsg` followed by attributes. Consumers parse neighbor destination, link-layer address, cacheinfo, VLAN, port, protocol, flags extension, and table-specific nested attributes depending on command.

## Dependencies

The header includes `<linux/types.h>` and `<linux/netlink.h>`.

## Integration Points

It integrates ARP/neighbor discovery management, neighbor table dumps, proxy entries, offload state reporting, router flags, and nexthop exception reporting.

## Risks

Classic `NTF_*` and extended `NTF_EXT_*` flags occupy separate namespaces despite overlapping bit values. Neighbor state is a bitmask with special values, so equality checks can be wrong. Cache timestamps use kernel-defined units from the ABI context.

## Test and Build Signals

Signals include neighbor add/delete/dump tests, ARP/ND cache state transitions, extended flag parsing, table statistics dumps, and nexthop exception attribute parsing.
