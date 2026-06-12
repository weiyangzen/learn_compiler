# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_flow.c

## Purpose

This file manages TC flow block binding for Prestera ports. It owns the shared `struct prestera_flow_block` lifetime, dispatches flower and matchall offload commands, binds/unbinds ACL rulesets to ports, and tracks ingress versus egress block state on each port.

## Important APIs and Data Structures

- `prestera_flow_block_setup()` is the public TC block setup entry point used by the netdev `ndo_setup_tc` callback.
- `prestera_flow_block_cb()` dispatches `TC_SETUP_CLSFLOWER` to flower handlers and `TC_SETUP_CLSMATCHALL` to matchall handlers.
- `prestera_flow_block_create()` initializes a new block with binding/template lists, net namespace, switch pointer, ingress flag, and matchall priority state.
- `prestera_flow_block_binding` records one port bound to a block plus a SPAN ID for mirroring.
- `prestera_flow_block` stores block-scoped ACL ruleset state, binding list, template list, matchall state, and ingress/egress direction.
- `prestera_block_cb_list` is the global driver list assigned to `f->driver_block_list`.

## Control Flow

`prestera_flow_block_setup()` accepts only clsact ingress and egress binders. For `FLOW_BLOCK_BIND`, `prestera_setup_flow_block_bind()` looks up an existing `flow_block_cb` for the kernel block and switch. If none exists, it creates a new `prestera_flow_block`, allocates a callback with release hook, increments the callback reference, binds the current port, and registers the callback with the kernel flow block. If the Prestera block already has an offloaded zero ruleset, binding also calls `prestera_acl_ruleset_bind()` for the new port.

For `FLOW_BLOCK_UNBIND`, `prestera_setup_flow_block_unbind()` finds the callback, destroys matchall mirror state on the block, unbinds the port, decrements the callback reference, removes the callback if this was the last user, and clears the port's ingress or egress block pointer.

Classifier callbacks are then handled by `prestera_flow_block_flower_cb()` for replace/destroy/stats/template operations and by `prestera_flow_block_mall_cb()` for matchall replace/destroy.

## Dependencies

The file depends on kernel flow offload APIs, list helpers, Prestera core structures, ACL ruleset binding functions, flower/matchall implementations, and SPAN state stored in each binding. It does not translate rules itself; it delegates rule semantics to `prestera_flower.c` and `prestera_matchall.c`.

## Integration Points

- `prestera_main.c` calls `prestera_flow_block_setup()` from `ndo_setup_tc`.
- `prestera_flower.c` consumes `struct prestera_flow_block` to create ACL rules and templates.
- `prestera_matchall.c` consumes block bindings to install or remove SPAN mirroring.
- ACL code supplies `prestera_acl_ruleset_bind()`, `prestera_acl_ruleset_unbind()`, and ruleset cleanup semantics.

## Risks

- Shared block lifetime is reference-counted through `flow_block_cb_incref()` and `flow_block_cb_decref()`. Incorrect reference handling can leak blocks or destroy them while still bound.
- `prestera_setup_flow_block_unbind()` destroys all matchall state for the block before unbinding one port, which is intentional for current matchall support but broad if matchall semantics evolve.
- `prestera_flow_block_destroy()` warns if template or binding lists are non-empty; teardown must remove all port bindings and clean templates first.
- `prestera_flow_block_is_bound()` only checks `ruleset_zero`, so future ruleset models need to preserve this meaning or update bind behavior.

## Test and Build Signals

- Build signal is successful compilation with TC flower and matchall offload types.
- TC validation should bind ingress and egress clsact blocks on one and multiple ports, then unbind in different orders.
- Functional tests should add, delete, and query flower filters and matchall mirror filters through the same block.
- Teardown tests should confirm no WARNs from non-empty binding/template lists during port removal and module unload.
