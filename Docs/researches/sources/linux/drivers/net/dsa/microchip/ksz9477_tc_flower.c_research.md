# Research: sources/linux/drivers/net/dsa/microchip/ksz9477_tc_flower.c

## Purpose

`ksz9477_tc_flower.c` translates a narrow subset of Linux TC flower classifier offloads into KSZ9477 ACL entries. It supports ingress flower rules matching basic EtherType and Ethernet source/destination addresses with full masks, and supports priority rewrite actions through ACL priority replacement. It rejects unsupported keys, masks, control flags, classid hardware traffic-class use, and non-priority actions.

## Important APIs and Data Structures

- Public entry points are `ksz9477_cls_flower_add()` and `ksz9477_cls_flower_del()`, declared in `ksz9477.h`.
- `ksz9477_flower_parse_key()` validates the flow dissector keys and delegates L2 parsing.
- `ksz9477_flower_parse_key_l2()` extracts `FLOW_DISSECTOR_KEY_BASIC` EtherType and `FLOW_DISSECTOR_KEY_ETH_ADDRS` source/destination MAC keys.
- `ksz9477_flower_parse_action()` validates actions and configures the ACL action entry.
- `ETHER_TYPE_FULL_MASK` requires an exact EtherType mask, and MAC masks must be broadcast/full masks.
- `KSZ9477_MAX_TC` is 7, matching the three-bit priority range used by the ACL action encoding.
- The implementation uses `struct flow_cls_offload`, `struct flow_rule`, `struct flow_dissector`, `struct flow_match_basic`, `struct flow_match_eth_addrs`, `struct flow_action_entry`, `struct netlink_ext_ack`, and per-port `struct ksz9477_acl_priv`.

## Control Flow

Adding a rule starts in `ksz9477_cls_flower_add()`. It retrieves the `struct ksz_device` from `ds->priv` and the per-port ACL private state from `dev->ports[port].acl_priv`. If ACL state is missing, it returns unsupported with an extack message. It records the current `entries_count` as `action_entry_idx` because a complex rule can consume multiple entries, and the first new entry stores the action.

The add path then calls `ksz9477_flower_parse_key()`. This rejects any dissector key other than basic, Ethernet addresses, and control, and rejects control flags through `flow_rule_match_has_control_flags()`. For supported L2 keys, it calls `ksz9477_flower_parse_key_l2()`.

`ksz9477_flower_parse_key_l2()` extracts an optional EtherType if its mask is full, optional source MAC if the key is nonzero and mask is full, and optional destination MAC under the same mask requirement. It calculates required ACL entries as two when both source and destination MACs are present, otherwise one, checks the 16-entry hardware/cache limit, and delegates construction to `ksz9477_acl_match_process_l2()`.

After keys are cached, `ksz9477_cls_flower_add()` calls `ksz9477_flower_parse_action()`. This rejects `TC_H_MIN(cls->classid)` hardware traffic-class use and accepts only `FLOW_ACTION_PRIORITY`. Priority values above 7 are rejected. The selected action entry is configured with `ksz9477_acl_action_rule_cfg()` and `ksz9477_acl_processing_rule_set_action()`.

Finally, add sorts the cached ACL entries by priority with `ksz9477_sort_acl_entries()` and synchronizes the table to hardware through `ksz9477_acl_write_list()`.

Deleting a rule starts in `ksz9477_cls_flower_del()`. It checks ACL state, removes cached entries whose cookie matches `cls->cookie` through `ksz9477_acl_remove_entries()`, and rewrites the hardware list with `ksz9477_acl_write_list()`.

## Dependencies

This file depends on `ksz9477.h`, `ksz9477_reg.h`, and `ksz_common.h`. It uses Linux flow dissector and flow action APIs, DSA switch state, netlink extended ACK messages, Ethernet address helpers, `BIT_ULL()`, `TC_H_MIN()`, and endian conversion for EtherType handling.

## Integration Points

- It is the TC flower frontend for the KSZ9477 ACL backend in `ksz9477_acl.c`.
- The per-port ACL state must already be initialized by `ksz9477_port_acl_init()` during port setup in `ksz9477.c`.
- The add/delete functions are intended to be called by the common KSZ or DSA TC offload path for classifier rules.
- Extack messages are used to report unsupported keys, masks, classid use, unsupported actions, priority overflow, and ACL capacity exhaustion to userspace tools such as `tc`.

## Risks

- The supported offload surface is intentionally small. Users may expect broader flower support, but IP, port, VLAN, police, drop, redirect, and many other actions/keys are rejected.
- Only full MAC and EtherType masks are supported. Partial masks return unsupported or invalid, depending on the field.
- `ksz9477_flower_parse_key_l2()` appends ACL entries before action parsing. If action parsing later fails, the cached entries are not rolled back in this function, which can leave unsynchronized cached state unless upper layers recover by deleting the failed cookie or reinitializing ACL state.
- Capacity checks are done before entry construction using current `entries_count`; concurrent rule operations would need external serialization by the TC/DSA path.
- `ingress` is accepted in public function signatures but not otherwise used here, so callers must only route supported ingress offloads into these functions.
- Priority action maps to ACL priority replacement only; it does not configure forwarding remap or VLAN PCP remarking.

## Test and Build Signals

- Build coverage should include TC flower offload support and the KSZ9477 ACL backend.
- Positive runtime tests should add flower rules for EtherType-only, source MAC, destination MAC, source-plus-destination MAC, and `skbedit priority` actions with priorities 0 through 7.
- Negative tests should verify useful extack errors for partial MAC masks, partial EtherType masks, unsupported dissector keys, control flags, unsupported actions, classid hardware TC use, priority above 7, and ACL entry exhaustion.
- Delete tests should verify rules are removed by cookie and that hardware ACL state is rewritten or disabled when the last rule is removed.
