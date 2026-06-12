# Research: sources/linux/include/net/netns/vsock.h

## Purpose
Defines per-network-namespace VSOCK mode and port state.

## Important APIs/Data Structures
`enum vsock_net_mode` distinguishes global and local modes. `struct netns_vsock` stores sysctl header, protected local port, current mode, child namespace mode, child-mode lock state, and global-to-host fallback flag.

## Control Flow
Sysctl/control paths configure mode and child namespace behavior. VSOCK socket paths read the namespace mode and port, with `port` protected by the VSOCK table lock.

## Dependencies
Depends on basic types and VSOCK locking conventions from AF_VSOCK implementation.

## Integration Points
Embedded in `struct net` to scope VSOCK behavior across parent and child network namespaces.

## Risks
Child namespace mode can be locked to global or local; updates must respect `child_ns_mode_locked`. Port access requires the external VSOCK table lock.

## Test/Build Signals
Runtime signals include expected global/local mode behavior, child namespace inheritance/locking, and sysctl visibility.
