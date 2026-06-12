# Research: sources/linux/net/netlink/policy.c

## Purpose
`policy.c` serializes kernel netlink attribute policies into netlink messages so userspace can discover accepted attribute types, ranges, lengths, masks, and nested policy relationships.

## Important APIs/data structures
- `struct netlink_policy_dump_state` tracks the current policy index, current attribute index, allocation count, and a linear table of policy pointer/maxattr pairs.
- `netlink_policy_dump_add_policy()` allocates or grows the state and recursively discovers nested policies.
- `netlink_policy_dump_get_policy_idx()` resolves a policy pointer/maxattr pair to its dump index.
- `netlink_policy_dump_attr_size_estimate()` estimates serialized space for one policy attribute.
- `netlink_policy_dump_write_attr()` writes one standalone policy attribute description.
- `netlink_policy_dump_write()` streams the current state attribute-by-attribute and advances cursors.
- `netlink_policy_dump_loop()` and `netlink_policy_dump_free()` drive dump iteration and cleanup.

## Control flow
Dump setup starts by adding a root policy. The add path deduplicates policy pointer/maxattr pairs, grows storage in chunks, then scans each policy for nested and nested-array entries and appends those policies too. The write path emits one attribute description per call, skipping rejected or unspecified entries, and advances `attr_idx` and `policy_idx` until all known policies are exhausted.

## Dependencies
This file depends on `<net/netlink.h>` policy types, validation helpers, nested attribute writing APIs, and skb allocation limits. Generic Netlink controller policy dumps call into it from `genetlink.c`.

## Integration points
`genetlink.c` uses this file to implement `CTRL_CMD_GETPOLICY`. `af_netlink.c` uses `netlink_policy_dump_attr_size_estimate()` and `netlink_policy_dump_write_attr()` to attach policy details to extended ACK errors. Userspace receives attributes in the `NL_POLICY_TYPE_ATTR_*` schema.

## Risks
The state stores raw policy pointers, so policies must remain stable for the dump lifetime. Nested-policy recursion is linearized without deep cycle detection beyond duplicate pointer/maxattr pairs. Size estimates are checked with warnings and must stay aligned with actual serialization. Attributes with function validation cannot expose detailed constraints.

## Test/build signals
Runtime signals include `CTRL_CMD_GETPOLICY` returning policy maps and concrete policy entries, nested policy indexes matching operation policy references, skipped rejected attributes producing no malformed nests, and extended ACK policy TLVs fitting the estimated size. Build signals include coverage for all supported `NLA_*` policy types.
