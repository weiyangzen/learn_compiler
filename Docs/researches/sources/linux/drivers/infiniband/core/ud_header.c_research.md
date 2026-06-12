# Research: sources/linux/drivers/infiniband/core/ud_header.c

## Purpose

This file builds and packs InfiniBand unreliable datagram packet headers. It initializes `struct ib_ud_header` fields for LRH, Ethernet, VLAN, GRH, IPv4, UDP, BTH, DETH, and optional immediate data, then serializes the selected headers into wire format through the generic RDMA packer.

## Important APIs/Data Structures

- `struct ib_ud_header` is the input and output object for header composition. Presence flags in the structure decide which protocol headers are packed.
- Static `struct ib_field` tables describe bit-level layout for LRH, Ethernet, VLAN, IPv4, UDP, GRH, BTH, and DETH headers.
- `STRUCT_FIELD()` binds a packed field to the corresponding `struct ib_unpacked_*` member offset and size.
- `ib_ud_ip4_csum()` computes the IPv4 header checksum from the unpacked IPv4 fields.
- `ib_ud_header_init()` fills defaults and derived lengths for a UD send packet.
- `ib_ud_header_pack()` emits the selected headers into a caller-provided buffer using `ib_pack()`.

## Control Flow

- Header initialization starts by rejecting UDP without an IPv4 or IPv6 header, suppressing GRH when an explicit IP header is used, and clearing the whole `ib_ud_header`.
- If LRH is present, the function sets local or global next-header bits and computes the LRH packet length from LRH, optional GRH, BTH, DETH, payload, ICRC, and padding.
- VLAN presence changes the Ethernet type to `ETH_P_8021Q`; IPv6 or GRH presence sets GRH version, payload length, and next-header; IPv4 presence sets basic IPv4 version, header length, total length, and UDP protocol.
- UDP length is derived from UDP, BTH, DETH, payload, and ICRC sizes. BTH opcode and pad count are then selected from the immediate-data flag and payload alignment.
- Packing walks the presence flags in wire order: LRH, Ethernet, VLAN, GRH, IPv4, UDP, BTH, DETH, and optional immediate data. The returned length is the number of bytes written.

## Dependencies

- `rdma/ib_pack.h` supplies `struct ib_field`, `ib_pack()`, protocol byte constants, opcode constants, and unpacked header structure definitions.
- Linux networking headers provide `ETH_P_8021Q`, `IPPROTO_UDP`, `struct iphdr`, and `ip_fast_csum()`.
- Exported symbols make the checksum, init, and pack helpers available to RDMA drivers and core paths that need software UD header construction.

## Integration Points

- Callers prepare a UD header with `ib_ud_header_init()`, fill caller-specific addressing fields such as LIDs, GIDs, QPNs, QKey, Ethernet addresses, or VLAN tags, and then call `ib_ud_header_pack()`.
- The pack tables form a local ABI with `ib_pack()`: changes to `struct ib_unpacked_*` layout or table offsets directly affect wire-format generation.
- RoCE-style Ethernet/IP/UDP encapsulation and native InfiniBand LRH/GRH encapsulation share the same `struct ib_ud_header` representation.

## Risks

- Length and padding calculations must match the InfiniBand and RoCE wire formats. Off-by-one or rounding mistakes can produce invalid packet lengths or checksums.
- The function assumes the caller-provided output buffer is large enough for all selected headers; it does not perform buffer-size validation.
- Presence flags can describe combinations that are syntactically allowed by this file but nonsensical for a given transport or device unless callers validate them.
- The bitfield tables are dense and manually maintained; incorrect offsets or sizes silently corrupt packed packet headers.

## Test/Build Signals

- Build signal: `ib_ud_ip4_csum`, `ib_ud_header_init`, and `ib_ud_header_pack` must export cleanly and match declarations in RDMA headers.
- Unit-style signal: known header inputs should produce expected byte lengths and byte-for-byte LRH/GRH/IP/UDP/BTH/DETH encodings.
- Negative signal: `ib_ud_header_init()` must return `-EINVAL` for UDP with no IPv4 or IPv6 header.
- Runtime signal: UD traffic using software-packed headers should be accepted by hardware and peer stacks, including immediate and non-immediate sends.
