# Research: sources/linux/include/soc/mscc/ocelot_vcap.h

## Purpose
This header defines the Ocelot VCAP classification model for ES0, IS1, and IS2 blocks. It describes TCAM/cache register fields, key and action field identifiers, typed key/action payload structures, private filter cookie helpers, and public filter management prototypes.

## Important APIs/Data Structures
Key data structures include `struct vcap_props`, `struct vcap_field`, typed match helpers such as `struct ocelot_vcap_u8`, `u16`, `u24`, `u32`, `u40`, `u48`, `u64`, `u128`, `struct ocelot_vcap_vid`, `struct ocelot_vcap_ipv4`, `struct ocelot_vcap_udp_tcp`, `struct ocelot_vcap_port`, key unions/structs for VLAN, ETYPE, LLC, SNAP, ARP, IPv4, and IPv6, `struct ocelot_vcap_action`, `struct ocelot_vcap_stats`, `struct ocelot_vcap_id`, and `struct ocelot_vcap_filter`. Public APIs are `ocelot_vcap_filter_add`, `ocelot_vcap_filter_del`, `ocelot_vcap_filter_replace`, and `ocelot_vcap_block_find_filter_by_id`.

## Control Flow
Control flow centers on creating an `ocelot_vcap_filter`, filling key/action fields, choosing block/type/priority/id, then adding, replacing, deleting, or looking up a filter. Hardware update flow is represented by cache and update-control macros for TCAM entries, actions, counters, moves, and initialization.

## Dependencies
It includes `<soc/mscc/ocelot.h>` and relies on Linux bit helpers. It references Ocelot types such as `enum ocelot_target`, `struct ocelot`, and port counts from the core header.

## Integration Points
VCAP is the classification integration point for VLAN rewriting, MRP traps/redirects, PTP traps, TC flower-like filtering, ACLs, and hardware offload rules. `vsc7514_regs.h` exposes chip-specific `vcap_props` arrays that match this contract.

## Risks
VCAP layouts are width-sensitive; a wrong field offset, key type, action type, or block choice can install a filter that matches unintended traffic. Cookie helpers must remain unique per block. Priority and block-id handling determine replacement/deletion behavior.

## Test/Build Signals
Build signals include VCAP users compiling against all struct and enum definitions. Runtime signals include successful rule add/replace/delete, TCAM BIST readiness, expected trap/redirect/rewrite behavior, counter updates, and no collisions among private filter cookies.
