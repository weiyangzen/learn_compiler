# Research: sources/linux/drivers/infiniband/sw/siw/iwarp.h

## Purpose
`siw/iwarp.h` defines SIW's wire-format constants, headers, bit masks, accessors, and enums for MPA, DDP, and RDMAP iWARP protocol processing. It is a protocol contract header for packet construction, parsing, and terminate/error handling.

## Important APIs/Data Structures
- MPA constants include protocol versions, request/reply keys, private data limit, revision flags, enhanced connection fields, marker and trailer structs.
- DDP/RDMAP common control is represented by `struct iwarp_ctrl`, `struct iwarp_ctrl_untagged`, and `struct iwarp_ctrl_tagged`.
- Operation headers include RDMA write, read request/response, send, send invalidate, and terminate structures.
- Inline helpers extract or set MPA revision, DDP version, RDMAP version/opcode, and terminate layer/type/code fields.
- Error enums define DDP, RDMAP, LLP, and terminate-layer error codes; `enum rdma_opcode` defines RDMAP operation opcodes.

## Control Flow
The header does not execute protocol state itself. SIW TX/RX and connection management code use these structures to interpret incoming FPDUs, generate outgoing headers, negotiate MPA setup, and build terminate messages on protocol errors.

## Dependencies
It depends on RDMA CM private data limits, Linux fixed-width types, byte-order helpers, and architecture bitfield endianness definitions.

## Integration Points
The SIW build links files that likely include this header for connection setup (`siw_cm.o`), QP transmit/receive (`siw_qp_tx.o`, `siw_qp_rx.o`), memory operations, and verbs integration. The header maps SIW's internal behavior onto standardized iWARP wire formats.

## Risks
Wire-format structs and bitfields are endian-sensitive. Incorrect masks or shifts would break interoperability. The terminate header uses C bitfields gated on endian macros, which requires careful compiler/layout assumptions. Constants for enhanced MPA negotiation must match peer expectations.

## Test/Build Signals
Build coverage should include supported endian configurations. Runtime tests should negotiate MPA v1/v2, parse tagged and untagged DDP segments, execute each RDMAP opcode, and validate terminate/error generation against interoperable iWARP peers.
