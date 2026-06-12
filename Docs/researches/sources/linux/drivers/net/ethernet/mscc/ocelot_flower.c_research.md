# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_flower.c

## Purpose

This file implements tc flower offload parsing for Ocelot VCAP blocks. It maps Linux flower chains, keys, and actions into Ocelot IS1, IS2, ES0, and optional PSFP hardware filters, including GOTO skeletons, VLAN modification, policing, redirect, mirror, trap, and gate actions.

## Important APIs/Data Structures

- Chain encoding uses `VCAP_BLOCK`, `VCAP_LOOKUP`, `VCAP_IS1_CHAIN()`, `VCAP_IS2_CHAIN()`, and `OCELOT_PSFP_CHAIN`.
- `struct ocelot_vcap_filter` is the central result object populated with block ID, lookup, PAG, ingress/egress port masks, key type, match fields, actions, and filter type.
- Exported APIs are `ocelot_cls_flower_replace()`, `ocelot_cls_flower_destroy()`, and `ocelot_cls_flower_stats()`.
- Dummy filters in `ocelot->dummy_rules` model non-optional GOTO relationships that do not need real TCAM entries.

## Control Flow

`ocelot_cls_flower_replace()` rejects non-root chains unless another filter points to them, resolves the chain to a block, reuses an existing shared ingress filter when possible, or allocates a new filter. `ocelot_flower_parse()` records priority/cookie, parses actions first, skips key parsing for PSFP, then parses supported keys.

Action parsing determines the target VCAP block and enforces block-specific constraints. IS2 supports drop, trap, redirect, mirror, and VCAP policing; IS1 supports VLAN pop, VLAN modify, priority, and PAG-setting GOTO from lookup 2; ES0 supports egress VLAN push/modify; PSFP supports police/gate delegation to optional ops. GOTO validation enforces the intended lookup pipeline.

Key parsing supports VLAN, selected Ethernet address matches, IPv4 protocol/address/L4 ports, basic EtherType, egress `ingress_ifindex` matching for ES0, and rejects unsupported dissector keys or unsupported combinations. Destroy and stats paths locate filters by cookie and block, remove shared ingress port masks when needed, delegate PSFP operations if present, and update flow stats from VCAP counters.

## Dependencies

The file depends on tc flower and flow action APIs, `ocelot_vcap.h`, `soc/mscc/ocelot_vcap.h`, `ocelot_police.h`, Ocelot port/netdev conversion ops, VCAP add/delete/replace/stat helpers, and optional PSFP operation hooks.

## Integration Points

`ocelot_net.c` routes `TC_SETUP_CLSFLOWER` into these functions. VCAP programming is delegated to the common VCAP layer. Police validation comes from `ocelot_police.c`. PSFP add/delete/stats are device-specific callbacks behind `ocelot->ops`.

## Risks

The chain encoding is UAPI, so constants cannot be changed without breaking user configurations. The parser rejects many valid-looking flower combinations because hardware key types are limited. The source contains duplicate lines such as repeated `offloadable_act_id` assignment, duplicated `int ingress_port`, and duplicated `if (ingress)`, which would be compile risks in a normal build. ES0 VLAN modify relies on patching action state after key parsing and requires a full VID mask.

## Test/Build Signals

Build signals include compilation of tc flower offload paths and VCAP symbols. Runtime signals include successful `tc filter add ... flower skip_sw` for supported chains/actions, extack messages for unsupported combinations, correct filter sharing across ingress ports, stats increments from `tc -s`, and PSFP delegation failures only when hardware ops are absent.
