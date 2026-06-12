# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_acl_flex_actions.h

## Purpose

This header defines the public ACL flexible-action builder API. It hides the internal action-set/resource implementation behind opaque `mlxsw_afa` and `mlxsw_afa_block` types, declares backend operations needed to allocate hardware resources, and exposes high-level append functions for ACL actions.

## Important APIs/Data Structures

- `struct mlxsw_afa_ops` is the backend contract. It supplies KVD action-set add/delete/activity operations, KVD forwarding-entry add/delete, counter allocation/free, mirror add/delete, policer add/delete, sampler add/delete, and the `dummy_first_set` encoding quirk.
- `struct mlxsw_afa` is the factory object returned by `mlxsw_afa_create()` and destroyed by `mlxsw_afa_destroy()`.
- `struct mlxsw_afa_block` is the per-rule action block built with `mlxsw_afa_block_create()`, finalized with `mlxsw_afa_block_commit()`, and released with `mlxsw_afa_block_destroy()`.
- Accessors `mlxsw_afa_block_first_set()`, `mlxsw_afa_block_cur_set()`, and `mlxsw_afa_block_first_kvdl_index()` expose encoded action set data and KVD linkage to callers.
- Control helpers `mlxsw_afa_block_continue()`, `mlxsw_afa_block_jump()`, and `mlxsw_afa_block_terminate()` set the final binding behavior.
- Append helpers cover drop, trap, trap-and-forward, mirror, forward, VLAN modify, QoS prio/DSCP/ECN/dsfield, allocated or allocated-on-demand counters, FID set, ignore, multicast router, IP rewrite, L4 port rewrite, policer, and sampler actions.

## Control Flow

- A model driver creates one `mlxsw_afa` with hardware-specific ops and keeps it as shared ACL infrastructure.
- For each ACL rule/action chain, code creates a block, appends actions in desired order, optionally finishes with continue/jump/terminate, commits the block, then programs the returned first action set or KVD pointer into the rule.
- Resources allocated while appending actions remain associated with the block until `mlxsw_afa_block_destroy()`.
- Drop-with-cookie callers can later map hardware cookie indexes back to flow cookies through `mlxsw_afa_cookie_lookup()`.

## Dependencies

- Kernel types: `linux/types.h`, `linux/netdevice.h`, `net/flow_offload.h`, `struct netlink_ext_ack`, `struct psample_group`, and `struct flow_action_cookie`.
- Implementation is in `core_acl_flex_actions.c`; model-specific behavior is injected by `struct mlxsw_afa_ops`.
- Callers must already understand mlxsw local ports, KVD indexes, SPAN/mirror agent IDs, policer indexes, and TC/flower action semantics.

## Integration Points

- Spectrum ACL/flexible-action code provides the `mlxsw_afa_ops` callbacks and uses this API to encode rules for hardware.
- TC flower offload paths pass `struct flow_action_cookie`, net devices, extack pointers, policer rates, sampler groups, and rewrite parameters through these functions.
- RX/drop accounting can call `mlxsw_afa_cookie_lookup()` to report which cookie caused a drop.

## Risks

- The header exposes encoded action buffers as `char *`; callers must not mutate committed or shared action-set buffers in a way that invalidates resource ownership or hash sharing.
- `mlxsw_afa_block_first_kvdl_index()` is only valid for blocks with a second KVD-backed set, so callers must respect backend `dummy_first_set` and commit expectations.
- Append helper order matters because hardware executes encoded actions sequentially and because commit can split sets.
- Backend ops must be symmetric. Every successful add/allocation callback must be safely undoable by the corresponding delete/free callback.
- Extack may be `NULL` on some internal callers; implementation paths must remain tolerant of that where used.

## Test/Build Signals

- Build signal: consumers compile against all append prototypes and provide a complete `mlxsw_afa_ops` object.
- API signal: creating, committing, activity-querying, and destroying blocks should exercise the lifecycle without warnings from the implementation.
- Offload signal: TC flower rules with drop, redirect, mirror, police, sample, VLAN/QoS rewrite, and NAT-style rewrites validate the append API surface.
