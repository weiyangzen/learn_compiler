# Research: sources/linux/drivers/net/ethernet/marvell/prestera/prestera_matchall.c

## Purpose

This file implements Prestera TC matchall offload support for mirroring. It accepts a narrow matchall form: one `mirred` action, protocol `ETH_P_ALL`, chain 0, and a Prestera destination port. It maps the operation to SPAN rules for every port bound to the flow block.

## Important APIs and Data Structures

- `prestera_mall_replace()` validates and installs a matchall mirror action.
- `prestera_mall_destroy()` removes SPAN rules from all block bindings and resets matchall priority state.
- `prestera_mall_prio_get()` exposes matchall min/max priority to flower code.
- `prestera_mall_prio_check()` validates ordering relative to existing flower rules.
- `prestera_mall_prio_update()` tracks min/max matchall priorities in `block->mall`.

## Control Flow

On replace, the function first requires exactly one action. It then verifies the action device is a Prestera netdev, TC can offload chain 0 for that device, the action is `FLOW_ACTION_MIRRED`, and the protocol is `ETH_P_ALL`. Priority is checked against installed flower filters: egress matchall cannot be inserted in front of existing flower rules, and ingress matchall cannot be inserted behind existing flower rules.

After validation, it resolves the mirror destination port from `act->dev` and iterates every `prestera_flow_block_binding` in the block. For each bound source port, it calls `prestera_span_rule_add(binding, port, block->ingress)`. If any add fails after partial success, it walks backward and deletes previously added SPAN rules. On success it updates priority bounds and marks `block->mall.bound = true`.

Destroy walks all bindings and calls `prestera_span_rule_del()`, then resets the priority bounds and bound flag.

## Dependencies

The file depends on TC matchall/offload APIs, Prestera netdev identity helpers, flow block state from `prestera_flow.h`, flower priority access, and SPAN rule helpers from `prestera_span.h`. It uses hardware-related behavior indirectly through SPAN.

## Integration Points

- Called by `prestera_flow.c` for `TC_SETUP_CLSMATCHALL` commands.
- Coordinates ordering with `prestera_flower.c` through `prestera_flower_prio_get()` and `prestera_mall_prio_get()`.
- Uses `prestera_span_rule_add()` and `prestera_span_rule_del()` to realize mirroring in hardware.
- Works across all ports bound to the same TC flow block.

## Risks

- Only one matchall action is supported, and only mirroring to a Prestera port. Other matchall actions return unsupported errors.
- Destroy removes all SPAN rules for the block; there is no per-cookie tracking in this file.
- Priority tracking stores only min/max and a single bound flag, so multiple matchall filters with different lifetimes would not be independently represented.
- `-EEXIST` from `prestera_span_rule_add()` returns immediately without rollback in that branch, so callers need to avoid duplicate installs.

## Test and Build Signals

- Build signal is successful compilation with `tc_cls_matchall_offload` and flow action helpers.
- Functional tests should add and remove ingress and egress matchall mirror filters and verify mirrored traffic.
- Negative tests should cover multiple actions, non-mirred action, non-Prestera mirror destination, non-`ETH_P_ALL` protocol, and non-chain0 offload.
- Priority tests should verify expected accept/reject behavior when flower filters already exist.
