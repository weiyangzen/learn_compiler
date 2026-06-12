# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_flower.c

## Purpose

This file implements tc-flower offload handling for the SJA1105 driver. It parses a restricted set of flower keys, maps supported actions to hardware policing or virtual-link operations, tracks offloaded rules by cookie, and cleans up rule state during deletion or teardown.

## Important APIs/Data Structures

- `sja1105_rule_find()` searches `priv->flow_block.rules` for an offloaded rule cookie.
- `struct sja1105_rule` instances track rule type, key, port mask, policer allocation, and virtual-link metadata.
- `priv->flow_block.l2_policer_used[]` tracks dynamic L2 policer allocation beyond the per-port statically reserved policers.
- `sja1105_cls_flower_add()`, `sja1105_cls_flower_del()`, and `sja1105_cls_flower_stats()` are the DSA classifier callbacks.
- `sja1105_flower_setup()` and `sja1105_flower_teardown()` initialize and free the flow-block rule list.

## Control Flow

- Add starts by parsing keys in `sja1105_flower_parse_key()`. Supported forms are broadcast destination MAC, VLAN PCP-only traffic class, DMAC-only VLAN-unaware virtual link, or DMAC+VID+PCP VLAN-aware virtual link.
- Each action is validated and executed: `POLICE` allocates or reuses an L2 policer, `TRAP` redirects to the CPU port, `REDIRECT` redirects to another DSA port, `DROP` creates a zero-destination virtual link, and `GATE` programs a gate schedule through virtual-link helpers.
- For virtual-link actions, scheduling configuration is delayed until route destinations have been populated; gate actions must be combined with redirect or trap.
- Delete finds the rule by cookie. Virtual-link rules are passed to `sja1105_vl_delete()`, while policer rules restore the affected lookup entry's `sharindx` back to the port default and free the rule if no ports remain.
- Stats only applies to virtual-link rules and delegates to `sja1105_vl_stats()`.

## Dependencies

- Includes `sja1105.h` for private driver state, rule definitions, table entries, and reload helpers.
- Includes `sja1105_vl.h` for virtual-link redirect, gate, delete, and stats helpers.
- Uses Linux flow dissector and flow action APIs, DSA port lookup, extack diagnostics, and kernel list management.
- Policer programming updates the static `BLK_IDX_L2_POLICING` table and applies it through `sja1105_static_config_reload()`.

## Integration Points

- `sja1105_main.c` registers this file through DSA `.cls_flower_add`, `.cls_flower_del`, `.cls_flower_stats`, and calls setup/teardown during switch setup/teardown.
- The policing path shares L2 policing table state with port policers, MTU enforcement, and static reload logic in `sja1105_main.c`.
- The virtual-link path integrates with the SJA1105 VL and TAS configuration paths and may trigger `sja1105_init_scheduling()` plus a virtual-links static reload.

## Risks

- The accepted key/action matrix is narrow. Unsupported masks, source MAC matches, protocol matches, unsupported police attributes, or gate-without-route combinations must return clear extack errors.
- Policer rules can span multiple ports through a shared cookie and `port_mask`; deletion must only free the hardware policer when the last port is removed.
- The file edits in-memory static table entries before static reloads; failed reloads can leave software state changed unless callers unwind carefully.
- Virtual-link rules prevent VLAN filtering changes elsewhere, so stale VL rules after failed deletion could block bridge reconfiguration.

## Test/Build Signals

- Build signal: flow-rule helper APIs, `sja1105_vl_*()` functions, and `struct sja1105_rule` fields must match this file's use.
- Runtime signal: `tc filter add ... flower ... action police` should either offload a supported broadcast/PCP rule or return a specific extack reason.
- Runtime signal: redirect, trap, drop, and gate actions should create VL rules and trigger successful static reloads for virtual links.
- Cleanup signal: deleting tc filters should remove list entries, release dynamic policer indices, and restore L2 policing table indirection.
