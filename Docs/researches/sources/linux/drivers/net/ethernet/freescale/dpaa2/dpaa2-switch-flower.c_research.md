# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch-flower.c

## Purpose

`dpaa2-switch-flower.c` implements TC flower and matchall offload support for DPAA2 Ethernet switch filter blocks. It translates supported flower keys and actions into DPSW ACL entries or reflection/mirroring configuration, maintains local rule lists ordered by priority/cookie, and provides mirror offload/unoffload helpers when ports join or leave shared filter blocks.

## Important APIs and Data Structures

- Public entry points include `dpaa2_switch_cls_flower_replace()`, `dpaa2_switch_cls_flower_destroy()`, `dpaa2_switch_cls_matchall_replace()`, `dpaa2_switch_cls_matchall_destroy()`, `dpaa2_switch_block_offload_mirror()`, `dpaa2_switch_block_unoffload_mirror()`, and `dpaa2_switch_acl_entry_add()`.
- `struct dpaa2_switch_filter_block` supplies the switch core pointer, ACL ID, port bitmap, ACL entry list, mirror entry list, and ACL rule count.
- `struct dpaa2_switch_acl_entry` stores a DPSW ACL key/config, priority, cookie, and list node.
- `struct dpaa2_switch_mirror_entry` stores a DPSW reflection config, cookie, and list node.
- Supported ACL actions are trap to control interface, redirect to another DPAA2 switch port, and drop.
- Supported mirror action is `FLOW_ACTION_MIRRED`, using one global mirror destination port per switch and either ingress VLAN or ingress-all reflection filters.

## Control Flow

Flower replace first verifies the rule has exactly one action. Trap, redirect, and drop are handled as ACL rules: the parser accepts basic, control, Ethernet addresses, VLAN, ports, IP, IPv4, and IPv6 address keys, but only fills fields implemented by DPSW ACL structures; it rejects unsupported control flags, TTL matching, ECN matching, and unsupported key sets. The action parser converts TC action to a DPSW ACL result. The entry is inserted into the local list by priority, then hardware precedence values are adjusted so higher-priority local entries maintain correct DPSW ordering.

Flower mirror replace validates that the destination is a DPAA2 switch port, enforces the single mirror destination constraint, requires a VLAN match with exact VLAN ID mask and no PCP/DEI matching, rejects duplicate VLAN mirror filters, creates a reflection entry, optionally programs the reflection interface, and applies the reflection config to every port in the filter block.

Matchall replace follows the same single-action rule. Trap/redirect/drop become empty-key ACL entries. Mirroring becomes ingress-all reflection and only one such mirror entry per block is allowed.

Destroy finds entries by cookie, removes either ACL or mirror state from hardware and local lists, and rebalances ACL precedence after deletion. Mirror offload/unoffload helpers apply or remove existing mirror configurations for a single port and unwind partial failures.

## Dependencies

The file depends on local `dpaa2-switch.h`, Linux flow dissector and TC flow-action structures, netlink extended ACK reporting, list handling, DMA mapping, and DPSW MC APIs such as `dpsw_acl_prepare_entry_cfg()`, `dpsw_acl_add_entry()`, `dpsw_acl_remove_entry()`, `dpsw_set_reflection_if()`, `dpsw_if_add_reflection()`, and `dpsw_if_remove_reflection()`.

## Integration Points

- Called by the DPAA2 switch TC setup path outside this file when flower or matchall filters are offloaded.
- Uses switch-port helpers such as `dpaa2_switch_port_dev_check()`, `dpaa2_switch_get_index()`, and VLAN membership data from `ethsw->ports[port]->vlans`.
- Shares the filter block's port bitmap so one block-level rule can be programmed on all participating switch ports.
- Hardware ACL programming uses DMA-mapped command buffers prepared by DPSW helper code.

## Risks

- ACL precedence management is subtle: insertion/removal shifts existing hardware entries by removing and re-adding them with new precedence values.
- Error unwinding must remove reflection filters already programmed on earlier ports and restore mirror-port state when initial mirror setup fails.
- Mirroring supports only one destination port for the whole switch; conflicting mirror rules return `-EBUSY`.
- Flower parser support is intentionally narrower than generic TC flower. Unsupported keys/actions must be rejected clearly to avoid incorrect hardware offload.
- VLAN mirror rules require the VLAN to already be installed on every port in the block.
- IPv6 address keys are listed as accepted in the used-key mask, but the parser does not populate IPv6 address fields in the shown code, so practical IPv6 matching support should be treated cautiously.

## Test and Build Signals

- Build validation requires switch core declarations, DPSW ACL/reflection APIs, TC flower/matchall structures, and flow dissector helpers.
- Runtime validation should cover flower trap/redirect/drop, matchall trap/redirect/drop, priority ordering, deletion by cookie, full ACL table rejection, mirror to a DPAA2 switch port, duplicate mirror rejection, multiple mirror-port rejection, VLAN mirror membership checks, port join/leave mirror offload/unoffload, and failure unwinding for partial hardware programming.
