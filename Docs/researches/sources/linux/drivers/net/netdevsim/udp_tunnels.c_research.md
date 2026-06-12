# Research: sources/linux/drivers/net/netdevsim/udp_tunnels.c

## Purpose
This file simulates UDP tunnel port offload tables for netdevsim. It records programmed VXLAN, GENEVE, and VXLAN-GPE ports, supports sync-table or set/unset operation modes, exposes table state through debugfs, and provides error injection.

## Important APIs/Data Structures
The public API is `nsim_udp_tunnels_debugfs_create`, `nsim_udp_tunnels_info_create`, and `nsim_udp_tunnels_info_destroy`. `nsim_udp_tunnel_info` describes two offload tables with four entries each. Runtime table arrays and debugfs state live in `netdevsim.udp_ports` and optionally shared arrays in `nsim_dev.udp_ports`.

## Control Flow
Device creation chooses per-netdev or shared table storage, creates `udp_ports/` debugfs files, duplicates the base `udp_tunnel_nic_info`, modifies callbacks and flags according to device-level debugfs settings, and assigns it to `dev->udp_tunnel_nic_info`. Set/unset callbacks consume `inject_error`, update the encoded table entry, and log operations. Sync-table copies all kernel-managed entries into simulator storage. The reset debugfs file clears table state and notifies the UDP tunnel core when the netdev is registered.

## Dependencies
The file depends on UDP tunnel NIC offload APIs, debugfs arrays, netdevice registration state, dynamic allocation, and simulator shared settings declared in `netdevsim.h`.

## Integration Points
`netdev.c` creates/destroys UDP tunnel info for PF devices. `nsim_udp_tunnels_debugfs_create` exposes device-wide knobs controlling sync-all, open-only, IPv4-only, shared table, and static IANA VXLAN behavior. Tunnel drivers and the UDP tunnel core program ports through `dev->udp_tunnel_nic_info`.

## Risks
The info structure is dynamically duplicated for test flexibility; destroy must free it and clear the netdev pointer. Shared mode is incompatible with open-only and explicitly rejected. The encoded table value combines port and type, so mismatched unset operations produce warnings. `inject_error` is one-shot and cleared after each callback.

## Test/Build Signals
Tests should program VXLAN and GENEVE ports, read debugfs table arrays, inject set/unset/sync errors, reset while registered, exercise sync-all versus set/unset modes, verify shared table behavior across ports, and validate open-only/shared rejection.
