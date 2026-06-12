# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_opcode.c

## Purpose
`rxe_opcode.c` is a protocol metadata table for RXE. It maps RDMA work-request opcodes to allowed QP types and maps InfiniBand packet opcodes to header masks, fixed header lengths, and per-header offsets used by packet construction, parsing, validation, and state machines.

## Important APIs/Data Structures
- `rxe_wr_opcode_info[]` names each supported `IB_WR_*` opcode and supplies a per-QP-type `enum rxe_wr_mask`.
- `rxe_opcode[RXE_NUM_OPCODE]` describes each packet opcode using `enum rxe_hdr_mask`, total fixed header length, and offsets for `RXE_BTH`, `RXE_RETH`, `RXE_AETH`, `RXE_DETH`, payload, and other protocol headers.
- The tables cover RC, UC, RD, and UD packet opcode families, though not every family is necessarily emitted by current RXE paths.

## Control Flow
There is no executable control flow beyond static initialization. Request posting and requester code consult `rxe_wr_opcode_info[]` to reject invalid work requests and choose packetization behavior. Receive code consults `rxe_opcode[]` after reading the BTH opcode to determine whether the opcode is known, how large the headers must be, whether it is a request or ack, and which operation class it belongs to.

## Dependencies
The file depends on RDMA opcode constants from core headers, `rxe_opcode.h`, and RXE header byte definitions from `rxe_hdr.h`.

## Integration Points
`rxe_req.c` uses the WR masks and packet masks for send-side packet sequencing. `rxe_recv.c` uses opcode masks and lengths for early validation. `rxe_resp.c` uses masks to drive responder checks, resource selection, execution, completions, and acknowledgments. Header accessor helpers in other RXE files rely on offsets defined here.

## Risks
Table mistakes can cause broad protocol corruption: incorrect lengths or offsets lead to malformed packets or out-of-bounds parsing; incorrect masks can bypass validation or choose the wrong responder branch. Unknown opcodes are zero-initialized, so receive code must keep rejecting zero mask or length before header-size math.

## Test/Build Signals
Compile-time coverage comes from references to RDMA opcode constants and header types. Runtime tests should exercise each supported WR opcode on each QP type, reject unsupported combinations, validate malformed packet rejection, and cover newer masks such as flush and atomic write.
