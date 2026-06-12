# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_model.h

## Purpose
`ixgbe_model.h` defines a compact parser/model table for programming ixgbe Flow Director filter fields from packet header matches. It maps header offsets to callbacks that populate `struct ixgbe_fdir_filter` and `union ixgbe_atr_input` masks, and it describes IPv4 next-header jumps to TCP or UDP field tables.

## Important APIs and Data Structures
- `struct ixgbe_mat_field` describes a matchable field: packet offset, programming callback, and ixgbe ATR flow type.
- `struct ixgbe_jump_table` holds parser state: current field table, filter input, mask, a link handle, and a child-location bitmap.
- `IXGBE_MAX_HW_ENTRIES` sets the hardware entry limit at 2045.
- `ixgbe_mat_prgm_sip` and `ixgbe_mat_prgm_dip` write IPv4 source and destination fields plus masks.
- `ixgbe_mat_prgm_ports` writes TCP/UDP source and destination ports plus masks from a 32-bit value.
- `ixgbe_ipv4_fields`, `ixgbe_tcp_fields`, and `ixgbe_udp_fields` are NULL-terminated match field arrays.
- `struct ixgbe_nexthdr` and `ixgbe_ipv4_jumps` define header transition rules from IPv4 protocol values to TCP or UDP field tables.

## Control Flow
Consumers walk the field arrays until a terminal `.val = NULL` entry. When a field matches, the callback writes the formatted Flow Director input and mask fields. IPv4 parsing can then consult `ixgbe_ipv4_jumps`: each entry describes where to find next-header data, how to mask it, and which child field table to use for TCP or UDP. The header itself only defines these tables and inline programming helpers.

## Dependencies
The file includes `ixgbe.h` and `ixgbe_type.h` for `struct ixgbe_fdir_filter`, `union ixgbe_atr_input`, ATR flow type constants, endian annotations, and driver core definitions. It has no Linux subsystem calls of its own.

## Integration Points
This header is intended for tc/flow offload or Flow Director parsing code elsewhere in the ixgbe driver. The field callbacks integrate with hardware filter programming by filling ixgbe's formatted ATR input. The jump table integrates with packet classification logic that interprets offsets and protocol fields.

## Risks
- The static arrays live in a header, so every translation unit including it gets private definitions; this is acceptable only if inclusion is tightly controlled.
- The port programming helper treats the low 16 bits as source and high 16 bits as destination; callers must supply values in that layout.
- Only IPv4 TCP and UDP paths are modeled here; unsupported protocols must be rejected by callers.
- Endian casts use `__force`, so correctness depends on the caller providing values in the expected byte order.

## Test and Build Signals
Build signals come from any object including this header, especially with Flow Director or flower offload code enabled. Behavioral tests should confirm IPv4 source/destination, TCP port, and UDP port matches program the expected `ixgbe_fdir_filter` fields, masks, and ATR flow types, and that entry accounting respects `IXGBE_MAX_HW_ENTRIES`.
