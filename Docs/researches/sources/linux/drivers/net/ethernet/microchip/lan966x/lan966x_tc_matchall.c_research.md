# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_tc_matchall.c

## Purpose

`lan966x_tc_matchall.c` implements matchall classifier offload for LAN966x clsact blocks. It supports a small action set for whole-port policing, mirroring, and goto-chain configuration, plus stats for the actions that expose counters.

## Important APIs/Data Structures

- `lan966x_tc_matchall()` is the public classifier entry point for replace, destroy, and stats commands.
- `lan966x_tc_matchall_add()` validates and offloads one action.
- `lan966x_tc_matchall_del()` removes the action associated with the TC cookie.
- `lan966x_tc_matchall_stats()` reports stats for policing or mirroring actions.
- `struct tc_cls_matchall_offload`, `struct flow_action_entry`, TC cookies, and `port->tc` IDs drive command routing.

## Control Flow

Replace requires exactly one action using `flow_offload_has_one_action()`. The sole action can be:

- `FLOW_ACTION_POLICE`, delegated to `lan966x_police_port_add()`;
- `FLOW_ACTION_MIRRED`, delegated to `lan966x_mirror_port_add()`;
- `FLOW_ACTION_GOTO`, delegated to `lan966x_goto_port_add()` with source and destination chain IDs.

Unsupported actions return `-EOPNOTSUPP` with an extack message.

Destroy compares the filter cookie against the port policing cookie and ingress/egress mirror cookies. Matching cookies route to the corresponding delete helper; otherwise the file assumes the cookie belongs to a goto action and calls `lan966x_goto_port_del()`.

Stats similarly route by cookie. Policer stats come from `lan966x_police_port_stats()`, mirror stats from `lan966x_mirror_port_stats()`, and goto stats are not supported.

## Dependencies

- `lan966x_main.h` for port TC state, helper declarations, and flow action types.
- Policing, mirroring, and goto helper implementations in other LAN966x files.
- TC matchall offload structures and flow action helpers from the kernel networking stack.

## Integration Points

- `lan966x_tc.c` dispatches `TC_SETUP_CLSMATCHALL` to this file for ingress and egress clsact blocks.
- Policing integrates with ANA policer configuration, mirroring with mirror-port setup, and goto with VCAP chain setup.
- TC cookies stored in `port->tc` state are the bridge between add, delete, and stats commands.

## Risks

- Only one action is supported. Userspace rules with multiple actions are rejected even when individual actions are otherwise supported.
- Delete falls back to goto deletion for unknown cookies, so stale or conflicting cookies can produce misleading delete errors from the goto path.
- Stats for goto actions are intentionally unsupported; callers expecting stats on every matchall filter receive `-EOPNOTSUPP`.
- Correct ingress/egress boolean propagation matters for mirror and police semantics.

## Test/Build Signals

- Build signal: policing, mirror, and goto helper declarations must remain compatible.
- Positive tests should add/delete ingress and egress matchall filters for police, mirred, and goto.
- Stats tests should verify police and mirror counters and confirm goto stats are rejected.
- Negative tests should install multi-action matchall filters and unsupported actions and assert extack errors.
