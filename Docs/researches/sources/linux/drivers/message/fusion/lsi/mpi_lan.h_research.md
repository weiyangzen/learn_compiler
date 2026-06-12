# Research: sources/linux/drivers/message/fusion/lsi/mpi_lan.h

## Purpose

`mpi_lan.h` defines MPI message layouts and helper masks for LAN send, receive-post, and reset operations on Fusion MPT adapters. It is a protocol header: host drivers fill request frames, firmware returns reply frames, and context-reply words are decoded with macros.

## Important APIs/Data Structures

- `MSG_LAN_SEND_REQUEST` and `MSG_LAN_SEND_REPLY` describe transmit requests with `PortNumber`, `MsgContext`, an MPI scatter-gather list, and a returned `BufferContext`.
- `MSG_LAN_RECEIVE_POST_REQUEST` posts receive buckets with `BucketCount` and an SGL; `MSG_LAN_RECEIVE_POST_REPLY` reports remaining buckets, packet offset/length, and one or more bucket contexts.
- `MSG_LAN_RESET_REQUEST` and `MSG_LAN_RESET_REPLY` reset the LAN side of a port.
- Context helpers `GET_LAN_PACKET_LENGTH`, `SET_LAN_PACKET_LENGTH`, `GET_LAN_BUCKET_CONTEXT`, `GET_LAN_BUFFER_CONTEXT`, and `GET_LAN_FORM` manipulate packed reply-context fields.
- State and option constants include `MPI_LAN_DEVICE_STATE_RESET`, `MPI_LAN_DEVICE_STATE_OPERATIONAL`, and `MPI_LAN_TX_MODES_ENABLE_LOOPBACK_SUPPRESSION`.

## Control Flow

The implied flow is request/reply based. A driver posts receive buckets, sends LAN packets through SGL-backed send requests, processes firmware replies, and decodes packed context words to map completions back to packet length, bucket identity, buffer identity, or original message context. Reset requests interrupt that normal flow to return the LAN device to a known state.

## Dependencies

The structures depend on base MPI scalar types from `mpi_type.h` and scatter-gather union types such as `SGE_MPI_UNION`, which are defined in the broader MPI headers. Common reply fields (`Function`, `MsgFlags`, `MsgContext`, `IOCStatus`, `IOCLogInfo`) align with the generic MPI message model.

## Integration Points

LAN messages integrate with Fusion MPT request and reply queues, IOC status handling, and SGL construction. The context macros are integration points with completion processing because firmware can return compact context replies instead of only full reply frames.

## Risks

- The packed context macros mutate their first argument in `SET_*` forms; callers must pass an lvalue and avoid side-effect expressions.
- Context bit widths are limited: packet length uses 16 bits, bucket context uses 11 bits, and buffer context uses 27 bits. Callers must mask or validate values before packing.
- The receive reply uses a trailing `BucketContext[1]` variable-length pattern, so consumers must size buffers according to `NumberOfContexts` and `MsgLength`.
- `MSG_LAN_RESET_REQUEST` has offset comments that imply reserved layout sensitivity; hand-built frames must follow actual fields, not assumptions from neighboring messages.

## Test/Build Signals

Build signals are compile-time compatibility with the MPI SGL definitions and no structure-field mismatches in LAN users. Runtime test signals would include successful receive bucket posting, correct packet-length/context extraction from completions, and clean reset replies with expected `IOCStatus`.
