# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_mrp.c

## Purpose

This file implements Media Redundancy Protocol support for Ocelot switchdev ports. It tracks ring membership, programs hardware traps for MRP control/test frames, optionally redirects MRP test frames between ring ports, and maintains locked MAC table entries for MRP multicast addresses.

## Important APIs/Data Structures

- `mrp_test_dmac` and `mrp_control_dmac` are the two multicast destination MACs used by MRP.
- `ocelot_mrp_add()` and `ocelot_mrp_del()` record or clear the ring ID on a port.
- `ocelot_mrp_add_ring_role()` and `ocelot_mrp_del_ring_role()` program or remove the role-dependent VCAP and MAC-table state.
- VCAP cookies from `OCELOT_VCAP_IS2_MRP_REDIRECT()` and `OCELOT_VCAP_IS2_MRP_TRAP()` identify internal MRP filters.

## Control Flow

MRP object add checks whether the switchdev object refers to the current netdev as primary or secondary MRP port, then stores the ring ID. Role add first rejects unsupported roles unless software backup is allowed. It saves the MRP multicast MACs to the blackhole PGID, then either adds a trap-only rule for non-MRC roles or, for an MRC role, finds the partner ring port, adds a redirect rule from the current port to its partner for MRP test frames, and adds a trap rule.

Deletion removes the trap and redirect filter for the port. If no remaining Ocelot port has a nonzero MRP ring ID, it also removes the locked MRP multicast MAC table entries.

## Dependencies

The file depends on Linux bridge/MRP switchdev objects, Ocelot VCAP helpers, MAC table helpers `ocelot_mact_learn()` and `ocelot_mact_forget()`, `ocelot_trap_add()`/`ocelot_trap_del()`, and Ocelot port private structures.

## Integration Points

`ocelot_net.c` forwards `SWITCHDEV_OBJ_ID_MRP` and `SWITCHDEV_OBJ_ID_RING_ROLE_MRP` add/delete events into this file. VCAP IS2 handles packet redirect/trap behavior, while the MAC table blackholes MRP multicast traffic not otherwise redirected or trapped.

## Risks

Partner-port lookup is based solely on matching `mrp_ring_id`; missing or stale ring IDs produce `-EINVAL` for MRC redirect setup. Error cleanup is only needed after partial redirect/trap programming and currently removes the redirect if trap add fails. Ring MAC cleanup assumes all active MRP roles correspond to nonzero `mrp_ring_id`.

## Test/Build Signals

Build signals include switchdev MRP and VCAP support. Runtime signals include successful MRP ring object add/delete, VCAP rules for trap/redirect, MRP test frames redirected between MRC ports, control/test frames trapped to software as expected, and MAC table cleanup when the last ring is removed.
