# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_ttc.c

## Purpose
Implements mlx5 traffic type classifier (TTC) flow tables. TTC tables classify packets by outer or inner L3/L4 protocol, optional tunnel protocol, and optional IPsec ESP decrypted state, then forward each traffic type to configured destinations.

## Important APIs/Data Structures
Public APIs include TTC create/destroy, inner TTC create, flow table getter, destination modification/default restore, tunnel support/protocol helpers, ESP group detection, and IPsec rule create/destroy. `struct mlx5_ttc_table` stores the flow table, groups, rules indexed by `enum mlx5_traffic_types`, tunnel rules, refcount, and mutex for IPsec rule changes. `struct mlx5_fs_ttc_groups` describes group counts/sizes and whether L4 type matching is used.

## Control Flow
Creation selects group layout based on namespace, L4 type capability, and IPsec RSS mode, creates a flow table sized to the group layout, creates flow groups in protocol order, and installs rules for all non-ignored destinations. Outer TTC can also install tunnel rules that forward to inner TTC tables. Inner TTC creation mirrors the logic using inner headers. Destination updates call `mlx5_modify_rule_destination()`. IPsec rule creation is reference-counted: first user adds decrypted ESP outer and inner rules forwarding to the appropriate default destinations, later users increment refcount, and destroy removes rules when the count reaches zero.

## Dependencies
Depends on mlx5 flow steering APIs, flow namespace lookup, Linux protocol constants, mlx5 NIC RX and port-selection field support capabilities, IPsec RSS metadata fields, and tunnel capabilities.

## Integration Points
Used by mlx5 Ethernet receive steering, LAG port selection, tunnel handling, and IPsec offload steering. `port_sel.c` creates TTC tables in the port-selection namespace and points TTC destinations at definer tables.

## Risks
Group size/order must match rule insertion expectations. ESP decrypted rule handling is skipped during normal rule generation and added later under mutex, so refcount errors can leak or prematurely delete rules. Capability selection between `ip_protocol` and `l4_type` matching changes match criteria. Destroy assumes `ttc` is valid and tears down groups in reverse creation order.

## Test/Build Signals
Test outer and inner TTC creation for kernel and port-selection namespaces, with and without L4 type field support, tunnel support, ignored destinations, and IPsec RSS. Verify destination modification/default restore, ESP rule refcounting, and cleanup after failed group/rule creation.
