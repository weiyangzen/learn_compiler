# Research: sources/linux/include/rdma/ib_pack.h

## Purpose
`ib_pack.h` defines generic field descriptors and unpacked header structures for packing and unpacking InfiniBand, Ethernet, IPv4, UDP, VLAN, GRH, BTH, and DETH headers. It also enumerates IB transport opcodes and header byte sizes.

## Important APIs/Data Structures
- Header-size constants cover LRH, Ethernet, VLAN, GRH, IPv4, UDP, BTH, DETH, atomic extension, XRC extension, and ICRC.
- `struct ib_field` describes bit-level mapping between a C structure and a wire buffer.
- Opcode constants define RC, UC, RD, UD, CNP, manufacturer-specific bases, and concrete transport operation opcodes through `IB_OPCODE()`.
- Unpacked header structures include LRH, GRH, BTH, DETH, Ethernet, IPv4, UDP, VLAN, and aggregate `struct ib_ud_header`.
- APIs include `ib_pack()`, `ib_unpack()`, `ib_ud_ip4_csum()`, `ib_ud_header_init()`, and `ib_ud_header_pack()`.

## Control Flow
Protocol code initializes an `ib_ud_header` describing which outer headers are present, fills or computes fields, then packs it into a wire buffer. Generic pack/unpack routines use `ib_field` descriptor arrays to map bit ranges in structures to network buffers.

## Dependencies
The header depends on `rdma/ib_verbs.h` for GID and MTU-related types and on UAPI Ethernet definitions for Ethernet header constants.

## Integration Points
It supports RDMA UD packet construction, RoCE/IP encapsulation, and consumers such as address utilities that need header byte sizes for MTU calculation.

## Risks
Bit offsets and field sizes in descriptors must match wire specifications exactly. Header-present flags in `ib_ud_header` must be consistent with the requested link/IP encapsulation. Opcode values are protocol ABI and should not be recomputed ad hoc by users.

## Test/Build Signals
Test signals include pack/unpack round trips for known headers, IPv4 checksum validation, UD header generation for IB and RoCE paths, and correct payload byte accounting with optional immediate data.
