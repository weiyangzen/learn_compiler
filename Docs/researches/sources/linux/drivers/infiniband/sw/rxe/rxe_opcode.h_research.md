# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_opcode.h

## Purpose
`rxe_opcode.h` defines RXE's compact classification language for work requests and packet opcodes. It declares masks that describe operation capabilities, header presence, request/ack direction, message position, and operation family.

## Important APIs/Data Structures
- `enum rxe_wr_mask` classifies posted work requests as send, write, read, atomic, local operation, flush, atomic write, and inline-capable.
- `struct rxe_wr_opcode_info` stores a name and per-QP-type WR masks.
- `enum rxe_hdr_type` enumerates protocol header slots such as BTH, RETH, AETH, ATMETH, DETH, FETH, and payload.
- `enum rxe_hdr_mask` marks which headers and semantic classes apply to a packet opcode.
- `struct rxe_opcode_info` stores opcode name, mask, fixed length, and offsets.

## Control Flow
The header has no runtime flow, but its masks drive many branch decisions. Callers combine masks to identify RDMA operations, packet starts/middles/ends, completion-generating receives, request packets, ack packets, loopback packets, and operations requiring remote key validation.

## Dependencies
It depends on the kernel `BIT()` macro through RXE include context and on RDMA opcode constants used by the corresponding table implementation in `rxe_opcode.c`.

## Integration Points
The declarations are consumed by request validation, packet building, receive validation, responder execution, and completion logic. `rxe_opcode[]` and `rxe_wr_opcode_info[]` are the shared protocol metadata for the RXE transport.

## Risks
Adding a new operation requires coordinated updates to both WR masks and packet opcode masks. Bit placement must not collide with `NUM_HDR_TYPES`-relative semantic bits. Composite masks such as `RXE_RDMA_OP_MASK` must include all operations that require MR/rkey checks.

## Test/Build Signals
Build catches missing table symbols but not semantic mask errors. Useful tests include unsupported opcode rejection, packet parser bounds checks, and operation-specific responder paths for flush and atomic write.
