# Research: sources/linux/include/net/netns/ieee802154_6lowpan.h

## Purpose
Defines per-network-namespace state for IEEE 802.15.4 6LoWPAN fragmentation sysctls and fragment queue directory.

## Important APIs/Data Structures
`struct netns_sysctl_lowpan` stores an optional fragment sysctl header. `struct netns_ieee802154_lowpan` groups that sysctl state with an `fqdir` pointer.

## Control Flow
Namespace initialization creates the fragment queue directory and optional sysctl header; receive/reassembly paths use the fqdir for fragment tracking.

## Dependencies
Depends on inet fragment queue infrastructure and `CONFIG_SYSCTL`.

## Integration Points
Embedded in `struct net` for 6LoWPAN fragmentation and reassembly behavior.

## Risks
Fragment queues must be namespace-scoped and cleaned up on namespace teardown. Sysctl pointers exist only in sysctl builds.

## Test/Build Signals
Runtime signals include 6LoWPAN fragment reassembly using the namespace fqdir and sysctl presence when enabled.
