# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_vl.c

## Purpose

This file implements SJA1105 Virtual Link offload for flower actions. It turns redirect and gate actions into SJA1105 VL lookup, VL policing, VL forwarding, VL forwarding-params, and TAS schedule data, handling PSFP-style matching, time-triggered gates, static config reload coordination, and error statistics for time-triggered VLs.

## Important APIs/Data Structures

- `sja1105_vl_redirect()` creates or updates non-critical VL forwarding rules from a flow cookie, key, ingress port, and destination port mask.
- `sja1105_vl_gate()` creates or updates time-triggered critical VL rules and validates gate timing, IPV, and unsupported action fields.
- `sja1105_vl_delete()` removes a port/rule association, rebuilds VL and gate state, and reloads relevant static config.
- `sja1105_vl_stats()` reads VL status counters and reports flow stats deltas.
- Internal helpers include `sja1105_insert_gate_entry()`, `sja1105_gating_cfg_time_to_interval()`, `sja1105_free_gating_config()`, `sja1105_compose_gating_subschedule()`, `sja1105_init_virtual_links()`, `sja1105_vl_key_lower()`, and `sja1105_find_vlid()`.
- Core state comes from `priv->flow_block.rules`, each `struct sja1105_rule` VL payload, static config tables, and `priv->tas_data.gating_cfg`.

## Control Flow

- Redirect setup validates whether the port is VLAN-aware or VLAN-unaware and requires the matching key type. It creates a rule if needed, updates ingress port and destination masks, then rebuilds VL static tables.
- Gate setup rejects cycle-time extension, requires base/cycle/entry intervals to be multiples of 200 ns, rejects zero or too-long intervals, rejects IntervalOctetMax, enforces one IPV per VL, stores gate entries, composes the global gate subschedule, rebuilds VL tables, and checks conflicts against taprio.
- `sja1105_init_virtual_links()` counts VL lookup rows, validates capacity and policer indices, clears old VL tables, populates lookup entries per ingress port, sorts them by the hardware-required key order, and creates policing/forwarding rows for critical time-triggered VLs.
- `sja1105_compose_gating_subschedule()` merges all time-triggered VL gate events into one sorted global cycle based on the longest cycle time, then converts absolute event times to intervals for TAS.
- Delete rebuilds both the global gate schedule and VL tables, then calls `sja1105_init_scheduling()` and reloads `SJA1105_VIRTUAL_LINKS`.

## Dependencies

- Includes `<net/tc_act/tc_gate.h>` for gate action entries and `<linux/dsa/8021q.h>` for tag_8021q VLAN defaults.
- Depends on `sja1105_vl.h`, which pulls in the main SJA1105 driver definitions.
- Uses static config table structures and constants from `sja1105_static_config.h`.
- Calls TAS helpers (`sja1105_init_scheduling`, `sja1105_gating_check_conflicts`) and main-driver helpers (`sja1105_static_config_reload`, `sja1105_frame_memory_partitioning`, `sja1105_rule_find`).
- Reads hardware status through SJA1105 SPI transfer and unpack helpers.

## Integration Points

- Flower/action parsing code calls these APIs to offload redirect, gate, delete, and stats operations.
- TAS consumes the global `gating_cfg` produced here to add a time-triggered VL subschedule.
- DSA VLAN state determines whether a VL key may be DMAC-only or must include DMAC, VID, and PCP.
- Static config reload applies VL table changes and TAS schedule changes to hardware.

## Risks

- VL lookup entries must be sorted exactly by MAC, VLAN ID, port, and VLAN priority; otherwise hardware lookup behavior is undefined.
- Gate and taprio schedules share hardware schedule tables, so conflicts between VL gates and port GCL entries can break both features.
- Rule cleanup on failure must unwind list membership, port masks, and allocated gate-entry arrays correctly to avoid stale flow rules.
- VLAN-unaware rules use tag_8021q default VID selection and include a FIXME about bridge changes, so bridge topology changes may require extra refresh logic.
- Stats only cover time-triggered VL error counters and report packet deltas based on accumulated timing/unreleased/length errors, not normal forwarded traffic.

## Test/Build Signals

- Build signal: enabled by `CONFIG_NET_DSA_SJA1105_VL`; the header provides stubs for disabled builds.
- Flow offload signal: redirect/gate requests should reject incompatible key types based on VLAN filtering state.
- Timing signal: gate configs with non-200 ns-aligned base/cycle/intervals, zero intervals, or oversized intervals should return extack errors.
- Runtime signal: successful gate offload should rebuild VL tables, rebuild TAS scheduling, and reload without static config validation errors.
- Stats signal: `sja1105_vl_stats()` should return hardware error deltas after reading the VL status registers for a matching VLID.

