# Research: sources/linux/drivers/message/fusion/lsi/mpi_fc.h

## Purpose

This header defines LSI Fusion-MPT MPI Fibre Channel direct-access messages. It provides the wire layouts and flags for link-service buffer posting, link-service responses, extended link-service sends, FC aborts, common transport sends, and primitive sends.

## Important APIs/Data Structures

- `MSG_LINK_SERVICE_BUFFER_POST_REQUEST` posts receive buffers for Fibre Channel link service traffic. It carries buffer flags/counts, common MPI message fields, and an `SGE_TRANS_SIMPLE_UNION` SGL.
- `MSG_LINK_SERVICE_BUFFER_POST_REPLY` returns received frame metadata: transfer length, transaction context, packed R_CTL/D_ID, CS_CTL/S_ID, TYPE/F_CTL fields, sequence fields, OXID/RXID, parameter, and `WWNFORMAT`.
- `WWNFORMAT` stores port and node WWNs as high/low `U32` words.
- `MSG_LINK_SERVICE_RSP_REQUEST` and `MSG_LINK_SERVICE_RSP_REPLY` send a link-service response, using the frame metadata from the posted buffer path plus an `SGE_SIMPLE_UNION` response payload.
- `MSG_EXLINK_SERVICE_SEND_REQUEST` and `MSG_EXLINK_SERVICE_SEND_REPLY` issue Extended Link Service commands, including `AliasIndex`, packed `MsgFlags_Did`, an ELS command code, SGL payload, and response length.
- `MSG_FC_ABORT_REQUEST` and `MSG_FC_ABORT_REPLY` abort all FC buffers, one exact FC buffer, a common transport send request, or an extended link-service send request.
- `MSG_FC_COMMON_TRANSPORT_SEND_REQUEST` and reply send Common Transport requests with CT command code, FC service type, alias index, packed DID/message flags, SGL payload, and response length.
- `MSG_FC_PRIMITIVE_SEND_REQUEST` and reply send a 4-byte FC primitive with flags controlling port, reset, stop, single send, wraparound, until-full, or forever modes.

## Control Flow

- For inbound link-service handling, the host posts one or more buffers with `MSG_LINK_SERVICE_BUFFER_POST_REQUEST`. Firmware completes with `MSG_LINK_SERVICE_BUFFER_POST_REPLY`, including the transaction context and Fibre Channel header fields needed to decide whether a response is required.
- If a response is needed, the host builds `MSG_LINK_SERVICE_RSP_REQUEST` from the reply metadata and points its SGL at the response payload. Completion arrives as `MSG_LINK_SERVICE_RSP_REPLY`.
- For outbound management exchanges, the host uses `MSG_EXLINK_SERVICE_SEND_REQUEST` for ELS commands or `MSG_FC_COMMON_TRANSPORT_SEND_REQUEST` for CT commands. Replies report `IOCStatus`, `IOCLogInfo`, and the response byte count.
- Abort flow uses `MSG_FC_ABORT_REQUEST` with an abort type and optional transaction context to cancel receive buffers or outstanding sends.
- Primitive-send flow is a small control path for low-level FC primitives; `SendFlags` select reset/stop/repeat behavior and the target port.

## Dependencies

- This file depends on MPI base types and pointer aliases such as `U8`, `U16`, `U32`, and `MPI_POINTER`.
- It uses MPI SGE definitions: `SGE_TRANS_SIMPLE_UNION` for posted buffers and `SGE_SIMPLE_UNION` for response/send payloads.
- Common MPI message conventions are shared with the rest of the header set: `Function`, `MsgFlags`, `MsgContext`, `MsgLength`, `IOCStatus`, and `IOCLogInfo`.
- The packed DID/R_CTL, SID/CS_CTL, F_CTL/TYPE, and CT/ELS fields align with Fibre Channel protocol semantics, while the header only supplies masks and shifts.

## Integration Points

- FC initiator/target driver code uses these layouts to exchange low-level FC management traffic with IOC firmware outside normal SCSI I/O.
- The link-service buffer-post path integrates with a receive-buffer pool; the `TransactionContext` returned in replies is later used for responses or aborts.
- Alias-aware environments integrate through `AliasIndex` on ELS and CT sends, matching the FC alias information exposed by config pages in `mpi_cnfg.h`.
- Error handling integrates through common MPI reply status fields, while transport-specific frame parsing uses the `MPI_FC_*_MASK` and shift macros.

## Risks

- The FC header fields are packed into shared `U32` words. Incorrect mask/shift use can swap message flags with DID, R_CTL with DID, CS_CTL with SID, or TYPE with F_CTL.
- Posted buffer replies may set `MPI_LS_BUF_POST_REPLY_FLAG_NO_RSP_NEEDED`; ignoring it can cause unnecessary or invalid link-service responses.
- Abort type selection is narrow and context-sensitive. Using an exact-buffer abort for a CT/ELS transaction, or vice versa, can fail to cancel the intended operation.
- `AliasIndex` was added after early versions; code that assumes it is reserved can address the wrong FC identity.
- `MPI_FC_PRIM_SEND_FLAGS_FOREVER` and related repeat flags can create persistent primitive transmission until explicitly stopped, so callers must pair them with a clear stop/reset policy.

## Test/Build Signals

- Build signal: consumers must compile with the base MPI types and SGE unions visible before including this header.
- ABI signal: offset comments define the expected wire layout for every message; structure size and field offset checks are useful for packed-message tests.
- Runtime signal: successful link-service buffer post, reply receipt, optional response send, and matching `MsgContext` validate the receive/respond path.
- Runtime signal: ELS and CT sends should complete with valid `ResponseLength`, `IOCStatus`, and `IOCLogInfo`.
- Failure signal: FC abort and primitive-send paths should be tested with firmware status handling, because most failures are reported by reply status rather than C-level return values.
