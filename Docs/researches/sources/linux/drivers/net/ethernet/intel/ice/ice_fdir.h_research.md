# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_fdir.h

## Purpose

`ice_fdir.h` declares the data model and public helper API for ICE Flow Director filters. It defines packet offsets used to generate hardware programming packets, Flow Director descriptor context fields, user-defined flexible match storage, IPv4/IPv6/protocol-specific filter payloads, the top-level `struct ice_fdir_fltr`, and function prototypes shared between the Flow Director core and ethtool integration.

The header is the contract between the ethtool-facing parser in `ice_ethtool_fdir.c`, the core packet/descriptor generator in `ice_fdir.c`, and other ICE driver setup/replay code.

## Important APIs and Data Structures

- Packet offset macros such as `ICE_IPV4_SRC_ADDR_OFFSET`, `ICE_IPV6_TCP_DST_PORT_OFFSET`, `ICE_IPV4_GTPU_TEID_OFFSET`, and `ICE_IPV6_NAT_T_ESP_SPI_OFFSET` define where `ice_fdir.c` writes fields into dummy programming packets.
- `ICE_FDIR_TUN_PKT_OFF` and `ICE_FDIR_MAX_RAW_PKT_SIZE` size and locate inner packet programming for tunneled filters.
- `ICE_FDIR_MAX_FLTRS` defines the maximum Flow Director filter count constant.
- `ICE_FDIR_IPV4_PKT_FLAG_MF` identifies the IPv4 more-fragments bit used in fragment programming packets.
- `enum ice_fltr_prgm_desc_dest` defines destination actions: drop, direct to queue, direct to queue group, or other.
- `enum ice_fltr_prgm_desc_fd_status` defines programmed filter status reporting behavior.
- `struct ice_fd_fltr_desc_ctx` is an intermediate software representation of the hardware Flow Director programming descriptor.
- `struct ice_rx_flow_userdef` stores a two-byte flexible word, offset, and enable marker from ethtool user-defined data.
- `struct ice_fdir_v4` and `struct ice_fdir_v6` store IP addresses, ports, protocol/next-header data, SPI, TOS/TC, TTL/hop-limit, and related match fields.
- `struct ice_fdir_udp_gtp`, `struct ice_fdir_l2tpv3`, and `struct ice_fdir_extra` hold protocol-specific GTP-U, L2TPv3, MAC, VLAN, ethertype, and user data.
- `struct ice_fdir_fltr` is the main software filter object, combining list node, flow type, match fields, masks, flex data, destination action, queue, VSI, counter, ID, and completion settings.
- `struct ice_fdir_base_pkt` maps a flow type to normal and tunneled dummy packet templates.

Public prototypes cover resource allocation, descriptor generation, packet generation, capacity reporting, duplicate detection, fragment support, filter lookup, counter updates, and sorted list insertion.

## Control Flow

This header does not implement control flow, but it shapes the Flow Director lifecycle:

1. The ethtool parser fills `struct ice_fdir_fltr` from `struct ethtool_rx_flow_spec`.
2. The hardware profile layer uses `flow_type` and masks to configure ICE flow extraction.
3. The programming path calls `ice_fdir_get_prgm_desc()` to serialize action/counter/VSI/FDID fields into `struct ice_fltr_desc`.
4. The programming path calls `ice_fdir_get_gen_prgm_pkt()` to copy a `struct ice_fdir_base_pkt` template and insert fields from `struct ice_fdir_fltr` at the offsets declared here.
5. The software list and counters are managed through `ice_fdir_find_fltr_by_idx()`, `ice_fdir_list_add_fltr()`, `ice_fdir_update_cntrs()`, and `ice_fdir_is_dup_fltr()`.

## Dependencies

The header depends on ICE hardware and flow definitions for `struct ice_hw`, `struct ice_fltr_desc`, `enum ice_fltr_ptype`, and related descriptor constants used by callers. It also assumes kernel networking types such as `struct ethhdr`, `ETH_ALEN`, `__be16`, `__be32`, and `struct list_head`.

The concrete implementations live in `ice_fdir.c`; ethtool-specific callers live in `ice_ethtool_fdir.c`.

## Integration Points

- `struct ice_fdir_fltr` is the shared object passed from ethtool parsing to duplicate detection, list storage, descriptor generation, packet generation, hardware programming, deletion, and replay.
- Offset macros integrate with the dummy packet templates in `ice_fdir.c`; the two must evolve together.
- Destination and status enums integrate with descriptor bit construction in `ice_fdir_get_prgm_desc()`.
- `struct ice_rx_flow_userdef` integrates ethtool `FLOW_EXT` data with raw field extraction and flex-word packet insertion.
- Resource allocation prototypes integrate Flow Director setup code with firmware-managed counter and filter-entry resources.

## Risks

- The offset constants are brittle because they encode packet-template layout. A mismatch between offsets and template bytes causes hardware to program the wrong match key.
- `struct ice_fdir_fltr` combines match data, masks, action, counters, and list linkage. Partial initialization by callers can produce invalid descriptors or duplicate comparisons.
- `ICE_FDIR_NO_QUEUE_IDX` is negative while queue fields are mixed signed and unsigned across the filter object; callers must preserve signed semantics for drop/no-queue actions.
- Bitfields in `struct ice_fdir_udp_gtp` depend on C layout conventions and should not be treated as wire-format portable outside the current usage pattern.
- Adding a new flow type requires coordinated updates to structures, packet templates, offset macros, parser validation, duplicate comparison, and replay/profile logic.

## Test and Build Signals

- Compile-time signals include successful inclusion from both `ice_fdir.c` and `ice_ethtool_fdir.c` with all ICE and kernel networking types resolved.
- Packet-generation tests should validate every offset macro used by `ice_fdir_get_gen_prgm_pkt()` against the matching dummy packet template.
- Flow Director add/delete/list tests should confirm `struct ice_fdir_fltr` fields are consistently populated from ethtool rules and survive list storage/retrieval.
- Boundary tests should cover `ICE_FDIR_MAX_RAW_PKT_SIZE`, tunnel inner offset handling, `ICE_FDIR_NO_QUEUE_IDX`, VLAN fields, flex-word offsets, and maximum filter count reporting.
