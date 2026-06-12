# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rep/tc.c

## Purpose
Implements representor TC offload integration for mlx5e. It handles direct and indirect TC blocks, flower/matchall setup, tunnel encap neighbour binding, reoffload triggers, action offload callbacks, and receive-side TC metadata restoration.

## Important APIs/Data Structures
`struct mlx5e_rep_indr_block_priv` records indirect block netdev, representor private pointer, binder type, and list node. Public APIs initialize/cleanup TC eswitch state, enable/disable reoffload work, register/unregister indirect netdevice events, attach/detach encap entries, update flows on neighbour changes, setup TC blocks, and process received skbs.

## Control Flow
Direct TC setup registers simple block callbacks for clsact ingress and flow-table offload. Flower replace/destroy/stats routes to common mlx5e TC helpers; matchall handles configure/delete/stats. Indirect setup validates supported devices such as tunnels, VLANs, passthru macvlan, bond-backed macvlan, and OVS internal-port cases, then binds flow block callbacks and tracks private state. Encap attach increments tunnel entropy refs, looks up/creates a neighbour entry, and links the encap under RCU. Neighbour updates take all flows from an encap, delete or add hardware flows as reachability changes, and restore MAC headers.

## Dependencies
Depends on netdevice/macvlan/VLAN/OVS helpers, `en_tc.h`, `en_rep.h`, `neigh.h`, eswitch chains, CT, mapping, tunnel, sample, IPsec RX/TX, internal port, and TC action modules.

## Integration Points
Receives CQEs from representor RX, decodes reg_c0/reg_c1 metadata, restores conntrack zone/tunnel/IPsec metadata through mapping and TC helpers, and either forwards via `dev_queue_xmit()` or passes to GRO. It cooperates with neighbour tracking and eswitch shared TC flow tables.

## Risks
Indirect block lifetimes depend on correct unbind cleanup and list removal. Encap update paths require RTNL and eswitch encap table lock ordering. Receive metadata handling must free skbs when TC update consumes/fails and must `dev_put()` forwarded devices.

## Test/Build Signals
Test direct cls_flower/matchall, FT offload chain restrictions, indirect tunnel/VLAN/macvlan/OVS blocks, neighbour-driven encap flow updates, action offload replace/destroy/stats, IPsec metadata restore, and representor RX forwarding/free paths.
