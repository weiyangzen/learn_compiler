# Research: sources/linux/include/rdma/tid_rdma_defs.h

## Purpose
`tid_rdma_defs.h` defines wire-format headers and opcode aliases for TID RDMA, an Intel/OPA-style extension that carries KDETH fields and links TID flow state back to regular verbs QPs.

## Important APIs/Data Structures
The file defines packet layout structs for TID RDMA read request/response, write request/response/data, resync, and ACK messages. Each layout starts with little-endian `kdeth0` and `kdeth1` fields and then protocol-specific big-endian fields such as `aeth`, `reth`, TID flow PSN/QP, verbs PSN/QP, and reserved padding.

The opcode namespace is rooted at `IB_OPCODE_TID_RDMA` (`0xe0`). The enum defines local opcode numbers and expands them through `IB_OPCODE(TID_RDMA, ...)`. `TID_OP(x)` maps a short name to a generated opcode. Work request aliases `IB_WR_TID_RDMA_WRITE` and `IB_WR_TID_RDMA_READ` reuse reserved verbs WR opcodes.

## Control Flow
Transmit and receive paths use the opcode values to classify TID RDMA packets, then cast or build the corresponding header struct. The request/response structs connect a TID flow to the original verbs QP and PSN space so transport code can coordinate specialized data placement with normal RDMA semantics.

## Dependencies
The header depends on `rdma/ib_pack.h` for base IB packet structures such as `struct ib_reth` and opcode construction macros. It uses Linux endian typedefs to express exact wire byte order.

## Integration Points
This file is consumed by low-level RDMA drivers and rdmavt packet engines that implement TID RDMA. It integrates with KDETH-capable packet parsing, verbs QP state, and driver-specific use of reserved WR opcodes.

## Risks
The structs are wire contracts, so endian mistakes, padding assumptions, or opcode mismatches can break interoperability. Reserved WR opcode reuse requires all relevant driver paths to agree on the aliases. Reserved fields should be initialized consistently to avoid peer rejection or future compatibility issues.

## Test/Build Signals
Build signals include packet engines compiling against each struct and opcode alias. Runtime signals include correct decode of TID read/write/resync/ACK traffic, interoperability with peers using the same TID RDMA format, and validation that generated opcodes match receive dispatch tables.
