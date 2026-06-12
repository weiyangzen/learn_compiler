# Research: sources/linux/include/net/netfilter/nf_conntrack_zones.h

## Purpose
This header defines helpers for conntrack zone selection and comparison.

## Important APIs and Data Structures
Helpers return a conntrack's zone, derive zone by direction or original direction, add a zone extension to a conntrack, match zones by direction, read a directional zone ID, compare two conntracks' zones, and compare a conntrack to any zone in another object.

## Control Flow
Packet classification attaches or consults zone data so identical tuples can exist in separate logical zones. Direction-aware helpers choose original or reply zone IDs based on packet direction.

## Dependencies
It depends on `nf_conntrack.h`, `nf_conntrack_extend.h`, and `struct nf_conntrack_zone` definitions from conntrack UAPI/core headers.

## Integration Points
It integrates nftables/iptables zone configuration, conntrack lookup, NAT, and expectations where zone isolation is required.

## Risks
Using the wrong direction or default zone can merge flows that should be isolated. Zone extension allocation failure must be handled before relying on non-default zones.

## Test and Build Signals
Build signals are conntrack zone users compiling. Runtime signals include same tuple tracked independently across zones and correct directional zone matching.
