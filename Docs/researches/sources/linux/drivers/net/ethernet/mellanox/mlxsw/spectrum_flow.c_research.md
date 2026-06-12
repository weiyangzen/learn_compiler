# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_flow.c

## Purpose
This file connects Linux TC block offload to Spectrum ACL flower and matchall offload handlers. It creates and destroys per-block driver private state, binds and unbinds ports to shared TC blocks for ingress or egress clsact, dispatches TC setup callbacks, and manages flow-block callback registration.

## Important APIs and Data Structures
`mlxsw_sp_flow_block_create()` allocates `struct mlxsw_sp_flow_block`, initializes its binding list and matchall list, and stores the Spectrum device and net namespace. `mlxsw_sp_flow_block_destroy()` warns if bindings remain and frees the block. Bindings are represented by `struct mlxsw_sp_flow_block_binding`, containing the port, ingress/egress direction, and list node.

The exported setup entry point is `mlxsw_sp_setup_tc_block_clsact()`. Static dispatch helpers include `mlxsw_sp_flow_block_cb()`, `mlxsw_sp_flow_block_mall_cb()`, and `mlxsw_sp_flow_block_flower_cb()`. A global `mlxsw_sp_block_cb_list` is used as the driver callback list for flow block infrastructure.

## Control Flow
On `FLOW_BLOCK_BIND`, `mlxsw_sp_setup_tc_block_bind()` looks for an existing flow block callback for the TC block and device. If absent, it creates a flow block and allocates a callback with `mlxsw_sp_tc_block_release()` as the release hook. It increments the callback refcount, binds the port/direction, stores the flow block on `ing_flow_block` or `eg_flow_block`, and registers the callback in the flow-block and driver lists if this is a new block.

`mlxsw_sp_flow_block_bind()` rejects duplicate bindings and direction-specific unsupported-rule blockers, binds matchall state to the port, allocates a binding object, optionally binds an existing ACL ruleset to the new binding, updates ingress/egress binding counts, and links the binding. Error paths unbind matchall state and free the binding.

On `FLOW_BLOCK_UNBIND`, the port pointer is cleared, the binding is removed, binding counts are decremented, ACL rulesets and matchall state are unbound, and the flow-block callback reference is decremented. When the last reference is gone, the callback is removed from lists; the flow-block release hook destroys private state.

TC callback dispatch rejects disabled flow blocks, then sends matchall replace/destroy to `mlxsw_sp_mall_*()` and flower replace/destroy/stats/template operations to `mlxsw_sp_flower_*()`.

## Dependencies
The file depends on `spectrum.h` for flow block, binding, port, ACL, flower, and matchall declarations. It uses Linux flow block infrastructure, TC setup type enums, list handling, net namespaces, and netlink extack messages.

## Integration Points
Netdevice TC setup paths call `mlxsw_sp_setup_tc_block_clsact()` for ingress and egress clsact blocks. ACL ruleset code binds existing rulesets to new port bindings. Matchall offload code handles mirror/policer-like block-wide entries. Flower offload code owns rule replacement, deletion, stats, and template lifecycle. The port struct caches the currently bound ingress and egress flow blocks for other Spectrum paths.

## Risks
Shared TC blocks can be bound to multiple ports and directions, so refcounting and binding-list integrity are critical. Direction-specific blocker counts prevent unsupported rules from later being bound to ingress or egress; those counts must be maintained by rule insertion/removal code outside this file. The unbind path ignores missing callbacks and only removes a callback when `mlxsw_sp_flow_block_unbind()` succeeds, so earlier state corruption could leave stale registrations.

## Test and Build Signals
Build signals include successful resolution of flower, matchall, ACL, and flow-block helpers. Runtime signals include ingress and egress clsact bind/unbind, shared-block binding across multiple ports, flower rule add/delete/stats/template operations, matchall replace/destroy, extack messages for unsupported direction blockers, and warning-free flow block release with an empty binding list.
