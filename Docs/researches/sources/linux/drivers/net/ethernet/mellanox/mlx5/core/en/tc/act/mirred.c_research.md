# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mirred.c

## Purpose
Implements FDB mirred/redirect action parsing for forwarding, encapsulation, VLAN-aware egress, OVS internal-port forwarding, LAG, and bareudp/MPLS combinations.

## Important APIs and Data Structures
Defines `mlx5e_tc_act_mirred` and `mlx5e_tc_act_redirect`. Helpers validate output devices, duplicate outputs, uplink forwarding, LAG/bond resolution, same-VF forwarding, VLAN device push/pop adjustments, and OVS master internal-port actions. It updates `mlx5_esw_flow_attr` destinations and parse attributes such as `mirred_ifindex`, `tun_info`, and `mpls_info`.

## Control Flow
Validation rejects missing devices, unsupported MPLS/VLAN-ETH combinations, too many outputs, invalid switch domains, and unsupported uplink forwarding. Parsing chooses among encapsulated mirred, same-switch forwarding, or OVS internal-port forwarding. Successful parsing appends a destination and sets `MLX5_FLOW_CONTEXT_ACTION_FWD_DEST`; redirect is terminating while mirred is not.

## Dependencies
Includes macvlan, VLAN, bareudp, bonding, tunnel encap, TC private headers, representor support, and LAG helpers. Depends on eswitch representor metadata and mlx5 internal-port support.

## Integration Points
Central action for eswitch FDB forwarding rules. It composes with tunnel encap, VLAN actions, MPLS push/pop, internal port mapping, and split-count logic used by subsequent actions.

## Risks
Forwarding validation is topology-sensitive. Incorrect LAG or VLAN device resolution can offload to the wrong vport. Duplicate destination tracking and output-count limits protect hardware constraints. Encapsulation state is consumed and reset here, so action order is critical.

## Test/Build Signals
Build requires representor, LAG, VLAN, and tunnel helper symbols. Runtime signals include FDB redirect/mirred offloads across representors, VLAN subinterfaces, bond masters, OVS internal ports, encap outputs, and extack messages for unsupported topologies.
