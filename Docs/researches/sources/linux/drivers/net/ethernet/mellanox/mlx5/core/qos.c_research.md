# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/qos.c

## Purpose
This file implements a small NIC QoS scheduling-element API on top of the generic scheduling commands in `rl.c`. It creates, updates, and destroys NIC hierarchy nodes used for queue-group scheduling, DWRR inner nodes, and bandwidth/rate-limit settings.

## Important APIs/Data Structures
Public APIs are `mlx5_qos_is_supported()`, `mlx5_qos_max_leaf_nodes()`, `mlx5_qos_create_leaf_node()`, `mlx5_qos_create_inner_node()`, `mlx5_qos_create_root_node()`, `mlx5_qos_update_node()`, and `mlx5_qos_destroy_node()`. The file builds firmware `scheduling_context` buffers and uses element types such as `SCHEDULING_CONTEXT_ELEMENT_TYPE_QUEUE_GROUP` and `SCHEDULING_CONTEXT_ELEMENT_TYPE_TSAR`.

## Control Flow
Support probing checks general QoS, NIC SQ scheduling, bandwidth share, and rate-limit capabilities. Leaf creation verifies queue-group element support, fills parent, element type, bandwidth share, and max average bandwidth, then sends create. Inner/root creation additionally verifies TSAR and DWRR support and fills TSAR attributes. Updates set the fields and modify bitmask for bandwidth share and max average bandwidth. Destroy forwards the node ID to the generic destroy command.

## Dependencies
The file depends on `qos.h`, QoS capability macros, scheduling element helpers implemented in `rl.c`, and firmware scheduling-context definitions.

## Integration Points
Higher-level NIC QoS and traffic-control code can build a hierarchy by creating a root, inner nodes, and leaf queue groups through this API. It shares the scheduling command layer with rate-limit and eswitch scheduling users.

## Risks
QoS support requires several independent firmware capabilities; checking only `mlx5_qos_is_supported()` is not enough for every element type. Node parent IDs and destroy ordering are caller-managed, so hierarchy leaks or invalid parent references are possible if error unwind is incomplete.

## Test/Build Signals
Runtime validation should cover unsupported capabilities, max leaf count calculation, root/inner/leaf creation, bandwidth update, and destroy ordering. Firmware errors from create/modify/destroy are the primary test signal.
