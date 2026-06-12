# Research: sources/linux/drivers/infiniband/hw/mlx5/fs.c

## Purpose
This file implements mlx5 IB flow steering. It translates legacy RDMA `ib_flow_attr` rules and raw mlx5 matcher UAPI into mlx5 flow tables/rules, manages flow actions such as modify-header and packet reformat, supports DEVX destinations and counters, creates optional counter flow rules, and implements steering-anchor resources for shared flow tables.

## Important APIs/Data Structures
- `parse_flow_attr()` converts RDMA flow specs for Ethernet, IPv4, IPv6, TCP, UDP, GRE, MPLS, VXLAN, tag, drop, action handle, and counters into mlx5 match criteria and actions.
- `mlx5_ib_create_flow()` and `mlx5_ib_destroy_flow()` implement standard verbs flow operations.
- `MLX5_IB_METHOD_FLOW_MATCHER_CREATE` creates raw flow matchers with namespace, priority, mask, and criteria enable state.
- `MLX5_IB_METHOD_CREATE_FLOW` creates raw matcher-based flows with DEVX/QP destinations, counters, tags, actions, drop, or default-miss behavior.
- `mlx5_ib_fs_add_op_fc()`, `mlx5_ib_fs_remove_op_fc()`, `mlx5r_fs_bind_op_fc()`, and `mlx5r_fs_unbind_op_fc()` manage optional counter flow rules globally and per QP.
- `MLX5_IB_METHOD_FLOW_ACTION_CREATE_MODIFY_HEADER` and `PACKET_REFORMAT` create reusable flow actions.
- `MLX5_IB_METHOD_STEERING_ANCHOR_CREATE` creates a userspace-visible anchor table that forwards to an internal flow table.
- `struct mlx5_per_qp_opfc` stores per-QP optional counter state.

## Control Flow
Legacy flow creation validates flags and priorities, creates or reuses the right flow table by flow type and direction, builds a destination to a TIR or port, parses flow specs into a `mlx5_flow_spec`, adds counters/actions, and installs rules. Raw flow creation starts from a flow matcher object, resolves destination rules through DEVX objects, raw packet QPs, drop, or default miss, optionally creates local flow counters, and inserts a rule into the requested namespace. Flow table acquisition maps user priorities and namespaces to arrays in `dev->flow_db`, lazily creating mlx5 flow tables with capability-dependent flags for decap/reformat. Optional counter setup creates RDMA RX/TX counter namespace rules for ECN CE packets, CNP packets, packet counts, byte counts, and per-QP variants. Steering anchor creation builds an unmanaged table with a drop rule and a goto rule pointing at the real flow table; anchor object destruction removes the goto reference but leaves table resources until device cleanup.

## Dependencies
The file depends on RDMA verbs/uverbs flow objects, mlx5 flow steering core APIs, mlx5 eswitch metadata, DEVX object definitions, mlx5 counter helpers, optional counter constants, network header helpers, and mlx5 capability macros for NIC RX/TX, FDB, RDMA RX/TX, and RDMA transport namespaces.

## Integration Points
`mlx5_ib_fs_init()` allocates `dev->flow_db`, initializes the lock, allocates per-port RDMA transport priority arrays, and installs `.create_flow`, `.destroy_flow`, and `.destroy_flow_action` ops. DEVX integration appears in raw flow destination resolution and flow-counter handling. Counter integration appears through `counters.h` helpers and optional counter flow counters. Representor and switchdev integration adds source-port or metadata matches and may target other vports/eswitches for RDMA transport namespaces.

## Risks
Flow parsing is sensitive to unsupported fields and inconsistent protocol constraints; missing validation can create broader matches than users intended. Flow-table refcounts drive destruction, so every successful rule insertion must pair with `put_flow_table()` on removal or error. Optional counter sharing between packet and byte counters requires careful shared-FC detection to avoid double destroy. Steering anchors deliberately keep some resources until device cleanup; incorrect cleanup timing could break userspace references or leak tables. Raw DEVX destinations must be validated so users cannot target unsupported object types or namespaces.

## Test/Build Signals
Build signals include successful uverbs method/object definitions and references to mlx5 flow steering symbols. Runtime tests should cover normal, multicast, leftovers, egress, and sniffer flows; raw matcher flows in NIC RX/TX, FDB, RDMA RX/TX, and RDMA transport namespaces; DEVX TIR/flow-table destinations; drop and default-miss flags; modify-header and packet-reformat actions; optional counter add/remove and per-QP bind/unbind; steering-anchor create/destroy; and cleanup after failed flow table or rule creation.
