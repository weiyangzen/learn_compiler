# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_matchall.c

## Purpose
This file implements TC matchall offload for Spectrum flow blocks. It supports whole-port mirror and sample actions, applies them to every currently bound port, handles later port bind/unbind, maintains rule counts and direction blockers, and enforces priority ordering relative to flower filters.

## Important APIs/Data Structures
- Public APIs: `mlxsw_sp_mall_replace()`, `mlxsw_sp_mall_destroy()`, `mlxsw_sp_mall_port_bind()`, `mlxsw_sp_mall_port_unbind()`, and `mlxsw_sp_mall_prio_get()`.
- `struct mlxsw_sp_mall_entry` is used by the surrounding driver and holds cookie, priority, ingress flag, action type, mirror destination/span id, sample parameters/span id, and list node.
- `struct mlxsw_sp_flow_block` owns the matchall list, min/max priorities, block binding list, rule counters, and ingress/egress blocker counters.
- `struct mlxsw_sp_mall_ops` provides generation-specific sample programming.

## Control Flow
Replacement validates that the rule has exactly one action, is on chain 0, is not mixed-bound, uses `ETH_P_ALL`, and respects flower priority ordering. It allocates a matchall entry, translates MIRRED or SAMPLE action fields into local state, then iterates all existing block bindings and applies the rule to each port. On partial failure it walks backward over already-programmed ports and removes the rule.

Destroy finds the entry by cookie, removes it from the block list, updates blocker/rule counters, removes hardware state from all bound ports, frees the entry with RCU, and recomputes matchall priority bounds.

Port bind/unbind replay or remove all current matchall rules for that port. Mirror actions allocate/bind SPAN agents and analyzed-port references. Sample actions configure psample trigger parameters and then call generation-specific sample add/delete.

## Dependencies
The file depends on TC matchall/flow action APIs, mlxsw SPAN support, mlxsw sample trigger support, and register MPSC for Spectrum-1 sampling. Spectrum-2 sampling reuses SPAN-to-CPU with the sampling session id.

## Integration Points
- Flower filters call `mlxsw_sp_mall_prio_get()` to prevent priority orders that hardware cannot preserve.
- Matchall calls `mlxsw_sp_flower_prio_get()` during replacement for the reverse check.
- Port lifecycle hooks call bind/unbind to project block-wide rules onto newly bound or removed ports.
- SPAN and sampling subsystems own the detailed hardware mirroring/sample resources.

## Risks
- Matchall is limited to chain 0, non-mixed blocks, and a single action; future changes must preserve hardware ordering semantics.
- RCU freeing is used because sampled RX packets can reference entries after deletion.
- Spectrum-1 only supports ingress sampling and limits rate by `MLXSW_REG_MPSC_RATE_MAX`; Spectrum-2 supports ingress/egress via SPAN probability.
- Rollback correctness matters because each action can hold multiple resources: SPAN agent, analyzed port, sample trigger parameters, and register state.

## Test/Build Signals
- TC tests should cover mirror/sample add/delete, port bind/unbind replay, rollback on one-port failure, priority conflicts with flower, and mixed-bound rejection.
- Spectrum-1 and Spectrum-2 sampling paths need separate coverage because they program different hardware mechanisms.
