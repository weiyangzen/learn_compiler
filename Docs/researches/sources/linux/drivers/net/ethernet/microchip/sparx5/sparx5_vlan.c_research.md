# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_vlan.c

## Purpose

This file manages Sparx5 VLAN membership masks, per-port VLAN ingress/egress configuration, PGID masks, bridge forwarding masks, and learning masks. It connects software VLAN/bridge state stored in `struct sparx5` and `struct sparx5_port` to ANA/REW hardware registers.

## Important APIs/data structures

- `void sparx5_vlan_init(struct sparx5 *sparx5)` enables VLAN handling and initializes VLAN-to-FID mapping for all VLAN IDs.
- `void sparx5_vlan_port_setup(struct sparx5 *sparx5, int portno)` writes initial PVID and VLAN-awareness state for one port.
- `int sparx5_vlan_vid_add(struct sparx5_port *port, u16 vid, bool pvid, bool untagged)` adds port membership to a VLAN and updates PVID/native VLAN state.
- `int sparx5_vlan_vid_del(struct sparx5_port *port, u16 vid)` removes membership and clears matching PVID/native VLAN state.
- `void sparx5_pgid_update_mask()`, `sparx5_pgid_clear()`, and `sparx5_pgid_read_mask()` manipulate 65-port PGID masks split across up to three 32-bit registers.
- `void sparx5_update_fwd(struct sparx5 *sparx5)` applies bridge forwarding and automatic learning masks.
- `void sparx5_vlan_port_apply(struct sparx5 *sparx5, struct sparx5_port *port)` applies per-port ingress filtering, VLAN awareness, egress tagging, and egress VID.

## Control flow

VLAN init enables global VLAN support and maps every VLAN ID to the same FID. VLAN add validates native VLAN uniqueness, sets the port bit in `sparx5->vlan_mask[vid]`, writes the mask to hardware, updates `port->pvid` when requested, and reapplies port VLAN config. VLAN delete ignores VID 0, clears the port bit, rewrites the mask, clears `pvid` or native `vid` if they matched, and reapplies the port.

Forwarding updates build register masks from `bridge_fwd_mask` and `bridge_lrn_mask`. For each bridged source port, forwarding allows all bridged ports except itself; unbridged ports get zero source masks. Learning is enabled only for ports present in both bridge forwarding and learning masks.

## Dependencies

- Includes `sparx5_main_regs.h` and `sparx5_main.h`.
- Uses `spx5_wr`, `spx5_rmw`, and `spx5_rd` register helpers.
- Uses hardware register macros for ANA L3 VLAN masks/config, ANA CL VLAN control/filtering, ANA AC PGID/source masks, ANA L2 learning, REW tag control, and REW port VLAN config.
- Uses bitmap helpers and `is_sparx5()` to handle wider Sparx5 register sets.
- Depends on fields such as `sparx5->vlan_mask`, `bridge_fwd_mask`, `bridge_lrn_mask`, `data->consts->n_ports`, and port `pvid`, `vid`, `vlan_aware`, `portno`, and `ndev`.

## Integration points

- Called by Sparx5 switchdev/bridge/VLAN paths when VLAN filtering, PVID, untagged VLAN, and bridge membership change.
- PGID helpers are shared with forwarding/multicast or port-group programming elsewhere in the Sparx5 driver.
- VLAN classification state affects packets before VCAP lookups, and classified VID/PCP/DEI fields are later visible to VCAP keysets and actions.
- REW egress VLAN programming determines how frames are tagged after forwarding and VCAP/rewriter decisions.

## Risks

- `sparx5_vlant_set_mask()` assumes the VLAN ID indexes `sparx5->vlan_mask`; callers must validate VID bounds before reaching this file.
- Only one untagged/native VLAN is allowed per port; attempts to add a second one fail with `-EBUSY`.
- VID 0 deletion is intentionally ignored to keep untagged traffic working, which differs from generic 8021q cleanup expectations.
- Non-Sparx5 variants only access the first 32-bit mask register because `is_sparx5()` gates registers 1 and 2; port counts and masks must match variant capabilities.
- `sparx5_pgid_update_mask()` logs an invalid port but does not return an error because it is `void`.

## Test/build signals

- Build coverage depends on register macros and Sparx5 core structures.
- Runtime tests should cover VLAN add/delete, PVID updates, untagged/native VLAN conflict handling, bridge forwarding updates, and driver unload behavior around VID 0.
- Hardware validation should inspect ANA VLAN masks, source masks, learning masks, and REW tag settings after switchdev operations.
- Packet tests should verify untagged ingress classification, tagged ingress filtering, egress untag/tag behavior, and blocked forwarding from self to self.
