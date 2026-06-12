# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_hdr.h

## Purpose
`rxe_hdr.h` defines RXE packet metadata and inline accessors for InfiniBand/RoCE transport headers embedded in sk_buffs.

## Important APIs/Data Structures
The central metadata structure is `struct rxe_pkt_info`, stored in `skb->cb` for received packets. Header structures include BTH, RDETH, DETH, RETH, FETH, ATMETH, AETH, ATMACK, IMMDT, and IETH. The file defines masks, syndrome constants, header-size enum values, and many inline getters/setters plus `bth_init`, `header_size`, `payload_addr`, and `payload_size`.

## Control Flow
Accessors either operate directly on a header pointer (`__bth_*`, `__reth_*`) or locate a header inside `pkt->hdr` through `rxe_opcode[pkt->opcode].offset[...]`. They perform endian conversions and mask reserved fields. Payload helpers compute data addresses and lengths using opcode metadata, BTH pad count, and ICRC size.

## Dependencies
The header depends on Linux skbuff layout, RXE opcode metadata, endian helpers, and RDMA opcode/header conventions. It assumes `sizeof(struct rxe_pkt_info) <= sizeof(skb->cb)` through `BUILD_BUG_ON`.

## Integration Points
Requester, responder, receiver, sender, completer, and ICRC code use these accessors to parse and construct packets. `rxe_icrc.c` relies on BTH and payload helpers. Opcode metadata from `rxe_opcode.c/.h` drives all offset-based header access.

## Risks
Inline header code is a high-blast-radius surface. Offset mistakes corrupt packet parsing. PSN/QPN/AETH masks must match the IB specification. The file appears to contain duplicated lines in `__bth_set_becn` and `deth_set_sqp`, which should be treated as suspicious in code review even if compilation succeeds. `payload_size` assumes `paylen` includes ICRC and is large enough.

## Test/Build Signals
Build signals include inline compilation across RXE objects. Runtime signals include packet encode/decode tests for RC/UC/UD, read/atomic/flush/immediate/invalidate headers, ICRC validation, and fuzzing malformed packet lengths/opcodes.
