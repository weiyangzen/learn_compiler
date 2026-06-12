# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_fdir.c

## Purpose

`ice_fdir.c` implements the core Flow Director mechanics used by the ICE driver. It defines dummy packet templates for supported filter packet types, builds Flow Director programming descriptors, fills generated programming packets from `struct ice_fdir_fltr`, allocates hardware Flow Director resources, maintains software filter counters and sorted filter lists, and detects duplicate filters.

This file is not the ethtool parser. It is the lower-level support library that turns already-validated filter data into the descriptor and packet form expected by ICE hardware.

## Important APIs and Data Structures

- `ice_fdir_pkt[]` maps `enum ice_fltr_ptype` values to base packet templates and optional tunnel packet templates.
- `ice_fdir_get_prgm_desc()` fills `struct ice_fltr_desc` from an `ice_fdir_fltr` for add or remove operations.
- `ice_fdir_get_gen_prgm_pkt()` copies the right base packet and inserts filter fields at fixed offsets.
- Resource helpers `ice_alloc_fd_res_cntr()`, `ice_free_fd_res_cntr()`, `ice_alloc_fd_guar_item()`, and `ice_alloc_fd_shrd_item()` wrap common Admin Queue resource counter allocation.
- `ice_get_fdir_cnt_all()` returns guaranteed plus best-effort Flow Director capacity from function capabilities.
- `ice_fdir_has_frag()` marks flow types that require an additional fragment programming packet.
- `ice_fdir_find_fltr_by_idx()` searches the sorted software list by filter ID.
- `ice_fdir_list_add_fltr()` inserts a filter into `hw->fdir_list_head` in ascending `fltr_id` order.
- `ice_fdir_update_cntrs()` updates global and per-flow active filter counts.
- `ice_fdir_is_dup_fltr()` compares a candidate filter against existing filters.

## Control Flow

Descriptor generation begins in `ice_fdir_get_prgm_desc()`. It initializes a local descriptor context with `ice_set_dflt_val_fd_desc()`, adjusts fields for drop/direct actions, queue index, queue group behavior, destination VSI, counter settings, completion reporting, FDID priority, add/remove command, and profile selection, then serializes the context into descriptor qwords with `ice_set_fd_desc_val()`.

Programming packet generation begins in `ice_fdir_get_gen_prgm_pkt()`. The function normalizes generic IPv4/IPv6 "other" flows to TCP/UDP/SCTP packet templates when the stored protocol requires it. It finds the matching template in `ice_fdir_pkt[]`, copies either the normal template or tunnel template, fills tunnel destination port when needed, and chooses `loc` as either the packet start or the inner packet offset for tunneled rules.

The packet field insertion switch then writes fields for each supported flow:

- Ethernet rules write destination/source MAC, ethertype, and optional VLAN tag/type layout.
- IPv4 TCP/UDP/SCTP rules reverse source and destination IPs/ports from Rx filter perspective to Tx programming perspective and write TOS, TTL, and MAC fields.
- IPv4/IPv6 "other" rules write IP addresses, protocol/next-header, traffic class/TOS, hop limit/TTL, and MAC where supported.
- GTP-U rules write outer IPv4 addresses, TEID, and QFI.
- L2TPv3, ESP, AH, NAT-T ESP, PFCP, and non-IP L2 flows write their protocol-specific ID, SPI, port, or ethertype fields.
- IPv6 transport rules write IPv6 addresses, ports, traffic class, hop limit, and MAC.
- Optional flexible word filters write `flex_word` at `flex_offset`.

Filter-list management is separate from hardware programming. `ice_fdir_list_add_fltr()` preserves sorted filter IDs for efficient lookup/listing. `ice_fdir_update_cntrs()` keeps `hw->fdir_active_fltr` and `hw->fdir_fltr_cnt[flow]` synchronized with software changes. `ice_fdir_is_dup_fltr()` scans same-flow filters and delegates field comparison to `ice_fdir_comp_rules()`.

## Dependencies

This file includes `ice_common.h`, which brings in the core ICE hardware definitions, descriptor layouts, packet type enums, resource allocation helpers, endian types, and list helpers. It depends on:

- Descriptor bitfield constants such as `ICE_FXD_FLTR_QW0_*` and `ICE_FXD_FLTR_QW1_*`.
- Packet offset macros and filter structures declared in `ice_fdir.h`.
- Tunnel-port discovery through `ice_get_open_tunnel_port()`.
- Hardware VSI conversion through `ice_get_hw_vsi_num()`.
- Admin Queue resource allocation wrappers `ice_alloc_res_cntr()` and `ice_free_res_cntr()`.
- Kernel byte-order, list, Ethernet address, and memory helpers.

## Integration Points

- `ice_ethtool_fdir.c` calls `ice_fdir_get_prgm_desc()` and `ice_fdir_get_gen_prgm_pkt()` before sending programming packets through the control VSI.
- The ethtool Flow Director layer uses `ice_fdir_find_fltr_by_idx()`, `ice_fdir_list_add_fltr()`, `ice_fdir_update_cntrs()`, `ice_fdir_is_dup_fltr()`, and `ice_fdir_has_frag()` when adding, deleting, listing, and replaying rules.
- Hardware capacity reporting in ethtool paths uses `ice_get_fdir_cnt_all()`.
- Resource allocation wrappers are available to setup code that reserves Flow Director counters and filter pools.
- Packet template coverage must line up with all flow types accepted by the ethtool parser and any other Flow Director client.

## Risks

- Packet insertion offsets are hard-coded and protocol-specific. Any change to a base packet template must preserve the matching offsets from `ice_fdir.h`.
- Source and destination fields are intentionally reversed for hardware Tx perspective. Removing that reversal would invert rule matching.
- `ice_fdir_get_gen_prgm_pkt()` assumes the caller provides a buffer large enough for `ICE_FDIR_MAX_RAW_PKT_SIZE`.
- Duplicate detection compares only selected fields for several flow types. If parser support expands, duplicate logic may need matching expansion.
- Some flow types supported in packet generation are not compared in `ice_fdir_comp_rules()`, so duplicate behavior for those types depends on whether they are exposed by higher layers.
- Fragment packet handling is currently limited to IPv4 "other" flow. Adding more fragmented flow support requires updating both detection and packet generation.
- Counter updates use signed increment/decrement on unsigned-looking state; delete paths must not call decrement for absent filters.

## Test and Build Signals

- Build signals include successful compilation of all packet templates, descriptor bitfield constants, and public prototypes in `ice_fdir.h`.
- Unit-style validation can compare generated packets for each supported `flow_type` against expected byte offsets for addresses, ports, protocol, VLAN, TEID/QFI, SPI, session ID, and flex word insertion.
- Runtime signals come from successful `ethtool -N` programming of representative IPv4, IPv6, Ethernet, and tunnel-aware rules through `ice_ethtool_fdir.c`.
- Regression checks should confirm rule listing remains sorted by `fltr_id`, duplicate rules are rejected, counter totals match the list, and delete operations restore counters.
- Fragment behavior should be tested for `IPV4_USER_FLOW` to ensure both normal and fragment programming packets are emitted.
