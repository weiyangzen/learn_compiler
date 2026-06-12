# Research: sources/linux/drivers/block/rnbd/rnbd-proto.h

## Purpose
This header defines the RNBD wire protocol shared by client and server. It fixes message types, on-wire message layouts, protocol versioning, access modes, and request-flag translation helpers between RNBD and the Linux block layer.

## Important APIs/Data Structures
- Protocol version constants are `RNBD_PROTO_VER_MAJOR` and `RNBD_PROTO_VER_MINOR`; default server port is `RTRS_PORT`.
- Message enums and structs cover session negotiation, open/close, open response, and I/O: `rnbd_msg_hdr`, `rnbd_msg_sess_info`, `rnbd_msg_open`, `rnbd_msg_open_rsp`, `rnbd_msg_io`, and `rnbd_msg_close`.
- `enum rnbd_access_mode` encodes RO, RW, and migration semantics; `rnbd_access_modes[]` maps them to strings.
- `enum rnbd_io_flags`, `rnbd_to_bio_flags`, and `rq_to_rnbd_flags` translate operations and flags like flush, FUA, discard, secure erase, write zeroes, sync, and no-unmap.

## Control Flow
Negotiation starts with `RNBD_MSG_SESS_INFO`, then `RNBD_MSG_OPEN`/`OPEN_RSP` establishes device properties, while `RNBD_MSG_IO` and `RNBD_MSG_CLOSE` handle steady-state traffic. Conversion helpers sit on the hot path of both request submission and server bio construction.

## Dependencies
Depends on Linux types, blk-mq request definitions, name/path limits, networking types, and RDMA includes. The conversion helpers depend on request op and flag helpers from the block layer.

## Integration Points
Included by both RNBD client and server implementations, their headers, and trace definitions. `BUILD_BUG_ON` checks in the client/server module init paths validate several message sizes against this contract.

## Risks
This file is ABI-critical: field size or ordering changes break interoperability. The flag conversion helpers are easy to get subtly wrong; for example, correctness depends on keeping Linux request-flag semantics aligned with RNBD bits across kernel changes.

## Test/Build Signals
Runtime safety comes mostly from compile-time structure-size checks and warning paths (`WARN`) on unknown operations. No dedicated selftests are present in this subset.
