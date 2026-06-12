# Research: sources/linux/include/net/net_namespace.h

## Purpose
This header defines the core network namespace structure, namespace reference helpers, per-network-namespace operation registration, possible-net pointer wrappers, sysctl registration, and route generation helpers.

## Important APIs and Data Structures
`struct net` is the central per-netns container with refcounts, namespace metadata, loopback/core/proc/sysctl state, device hash/list state, protocol substructures, generic pointers, trackers, and cleanup work. APIs include namespace copy/get/put helpers, fd/pid/id lookup, peer ID allocation, pernet registration, sysctl registration, route generation bump/read helpers, and iteration macros. `struct pernet_operations` describes init/pre_exit/exit/exit_batch/id/size hooks for subsystems.

## Control Flow
Creating a namespace copies or initializes `struct net`, then registered pernet subsystems/devices run init hooks. References are acquired with `get_net()`/`maybe_get_net()` and released with `put_net()`, optionally tracked for debug. Cleanup runs pre-exit/exit/batch hooks and waits through barriers. Subsystems store per-net data through pernet IDs and `net_generic` storage.

## Dependencies
It depends on namespace core, user namespaces, refcounts/ref trackers, lists, spinlocks/mutexes, ucounts, sysctl, proc, BPF, netdevice state, and many protocol-specific per-net headers.

## Integration Points
Every network subsystem uses this header to access per-net state. It integrates netdevices, routing, netfilter, IPv4/IPv6, MCTP/IEEE802154 lowpan, sysctls, proc, and namespace lifecycle callbacks.

## Risks
Netns lifetime is subtle: cleanup ordering, passive references, tracker allocation/free, and possible-net behavior differ with `CONFIG_NET_NS`. Per-net operation IDs and sizes must match allocation expectations. Route generation increments must use the right namespace.

## Test and Build Signals
Build signals include both netns-enabled and disabled configurations. Runtime signals include namespace create/delete, pernet init/exit ordering, sysctl registration per netns, peer ID lookup, route cache invalidation, and no netns ref_tracker leaks.
