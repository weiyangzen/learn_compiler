# Research: sources/linux/fs/lockd/netns.h

## Purpose
`netns.h` defines lockd's per-network-namespace state. It centralizes counters, server configuration, grace-period work, lock-manager state, and NSM handle lists.

## Important APIs/Data Structures
`struct lockd_net` contains `nlmsvc_users`, next host-GC time, host count, `gracetime`, TCP/UDP ports, delayed grace-period work, `struct lock_manager lockd_manager`, and `nsm_handles`. The header declares `extern unsigned int lockd_net_id` for `net_generic()` lookup.

## Control Flow
The header has no direct runtime flow. Its fields are read and updated by lockd service startup/shutdown, host cache GC, procfs grace controls, netlink server configuration, and NSM handle management.

## Dependencies
It includes VFS, file lock, and network namespace generic support. It depends on the kernel's per-net generic storage mechanism and VFS lock-manager types.

## Integration Points
`host.c` uses `nrhosts` and `next_gc`. `mon.c` uses `nsm_handles`. `procfs.c` reads `lockd_manager` to expose/end grace. Netlink server get/set handlers use `gracetime`, `tcp_port`, and `udp_port`. Service code outside this subset manages `nlmsvc_users` and `grace_period_end`.

## Risks
Per-net namespace isolation depends on every user retrieving the correct `lockd_net` through `lockd_net_id`. Missing initialization of list/work fields would corrupt host or NSM management. Grace-period and port settings need synchronization in their writer paths.

## Test/Build Signals
Signals include running lockd in multiple network namespaces, independent netlink/procfs grace state, host GC per namespace, and clean namespace teardown without leftover NSM handles or host counts.
