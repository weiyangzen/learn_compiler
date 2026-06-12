# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/vxlan.c

## Purpose
This file manages the set of UDP destination ports that mlx5 hardware treats as VXLAN tunnel ports. It programs firmware add/delete commands and maintains an RCU-readable software hash of configured ports.

## Important APIs/Data Structures
Public APIs are `mlx5_vxlan_create`, `mlx5_vxlan_destroy`, `mlx5_vxlan_add_port`, `mlx5_vxlan_del_port`, `mlx5_vxlan_lookup_port`, and `mlx5_vxlan_reset_to_default`. `struct mlx5_vxlan` stores the core device, a 16-bucket hash table, and a mutex serializing add/delete operations. `struct mlx5_vxlan_port` stores a hash node and UDP port.

## Control Flow
Creation checks VXLAN stateless tunnel capability and PF status, allocates state, initializes the lock/hash, and adds the default IANA VXLAN UDP port. Adding a port allocates a node, sends `ADD_VXLAN_UDP_DPORT`, then inserts the node under the mutex with RCU hash insertion. Deleting locks, finds the node, removes it with RCU deletion, waits for readers, sends the delete command, and frees it. Destroy removes the default port, warns if the hash is not empty, and frees the object. Reset-to-default deletes all non-default ports.

## Dependencies
The file depends on mlx5 firmware commands for VXLAN UDP ports, mlx5 Ethernet tunnel capabilities, PF detection, kernel hashtable/RCU primitives, mutexes, and the default VXLAN port from `<net/vxlan.h>`.

## Integration Points
Core initialization creates `dev->vxlan` during one-time setup and destroys it during cleanup. Tunnel offload and packet parsing paths can add/delete or lookup VXLAN UDP ports to keep firmware parser state aligned with user configuration.

## Risks
`mlx5_vxlan_add_port` does not check for duplicate software entries before sending the add command, so callers must avoid duplicate adds. Deletion ignores the firmware delete return value and always frees the software node once found. `mlx5_vxlan_lookup_port` returns false for unsupported/error pointers, making unsupported and absent-port cases indistinguishable.

## Test/Build Signals
Build requires `CONFIG_VXLAN` for real functions; otherwise stubs return unsupported. Runtime tests should cover unsupported devices, default port insertion/removal, add/delete/lookup, duplicate add behavior through callers, reset-to-default preserving port 4789, and RCU lookup during deletion.
