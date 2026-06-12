# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_vcap.c

## Purpose

`ocelot_vcap.c` implements the Microsemi/MSCC Ocelot VCAP programming layer. It packs high-level ACL/filter objects into ES0, IS1, and IS2 TCAM cache registers, manages ordered rule lists, preserves packet counters while shifting entries, initializes VCAP hardware, and allocates shared auxiliary resources such as VCAP policers and mirrors.

## Important APIs/data structures

- `struct vcap_data` is the temporary packed representation for entry bits, masks, action bits, counters, type-group bits, and computed offsets.
- `vcap_cmd()` and `vcap_row_cmd()` drive the hardware update engine with read, write, move, and initialize commands.
- `vcap_key_*_set()` and `vcap_action_set()` are the bitfield packing helpers used by all VCAP blocks.
- `is2_entry_set()`, `is1_entry_set()`, and `es0_entry_set()` translate `struct ocelot_vcap_filter` into hardware rows.
- Exported APIs include `ocelot_vcap_policer_add()`, `ocelot_vcap_policer_del()`, `ocelot_vcap_block_find_filter_by_id()`, `ocelot_vcap_filter_add()`, `ocelot_vcap_filter_del()`, `ocelot_vcap_filter_replace()`, and `ocelot_vcap_init()`.

## Control flow

- Initialization calls `ocelot_vcap_init()`, installs the discard policer, initializes each `ocelot->block[i].rules` list, detects VCAP constants from hardware, and clears entry/action/counter memory.
- Rule insertion first checks IS2 MAC_ETYPE exclusivity, acquires mirror/policer resources if requested, inserts the filter into a priority-sorted list, shifts lower-priority rules down while reading back counters, and writes the new packed entry.
- Rule deletion finds the list index, releases auxiliary resources, removes and frees the filter, shifts following rules up while preserving counters, and writes a zeroed entry at the tail.
- Counter updates read the hardware counter for the current list index and then rewrite the same rule with a zero packet count to clear hardware state.
- Entry writers read the target row into cache, compute full/half key offsets, patch only the relevant sub-entry, write action/counter fields, and commit the row back to hardware.

## Dependencies

- Uses Ocelot core register accessors such as `ocelot_target_read()`, `ocelot_target_write()`, `ocelot_rmw_gix()`, and indexed variants.
- Depends on VCAP metadata in `ocelot->vcap[]`, supplied for VSC7514 by `vsc7514_regs.c`.
- Uses common Ocelot filter types from `<soc/mscc/ocelot_vcap.h>` and local declarations from `ocelot_vcap.h`.
- Uses `ocelot_police.h` for `qos_policer_conf_set()` and policer modes.
- Uses Linux list, refcount, allocation, bitfield, and polling helpers.

## Integration points

- TC flower offload code feeds `struct ocelot_vcap_filter` objects into the exported add/delete/replace/stat APIs.
- Switchdev/trap/mirror paths depend on shared Ocelot state initialized by `ocelot_vcap_init()`.
- Hardware-specific register maps and VCAP field offsets come from `vsc7514_vcap_props`.
- IS2 programming interacts with per-port `ANA_PORT_VCAP_S2_CFG` knobs when MAC_ETYPE and protocol-specific keys would otherwise conflict.

## Risks

- Bit packing is offset-sensitive; incorrect `vcap_props` field widths or type-group calculations can corrupt unrelated TCAM sub-entries.
- Rule shifting rewrites hardware entries one by one, so missed counter readback or wrong list index handling can lose statistics or duplicate stale rules.
- IS2 MAC_ETYPE exclusivity is enforced by software and port configuration side effects; adding new key types without updating the conflict checks can break matches.
- Policer and mirror resources must be released on all failure paths to avoid leaked hardware state.
- The source contains suspicious duplicate statements and braces in the local tree, which are strong compile-review signals.

## Test/build signals

- Build coverage should compile this file with the Ocelot switch driver and VCAP headers enabled.
- Probe-time signals include successful `ocelot_vcap_init()` after VCAP constants are read and the discard policer is configured.
- Runtime validation should exercise ES0, IS1, and IS2 flower rules, priority insertion/deletion, counter reads, policer actions, mirror actions, and IS2 MAC_ETYPE conflict rejection.
- Negative tests should include invalid policer input, rule deletion of unknown cookies, unsupported key mixes, and repeated add/delete cycles that verify counters and list counts remain consistent.
