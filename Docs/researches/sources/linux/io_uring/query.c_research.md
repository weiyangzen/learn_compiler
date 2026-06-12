# Research: sources/linux/io_uring/query.c

## Purpose
Implements the `IORING_REGISTER_QUERY` facility, allowing userspace to query io_uring-supported opcode counts, setup/enter/SQE flags, zero-copy receive capabilities, and shared CQ ring layout metadata.

## Important APIs/Data Structures
`union io_query_data` is the maximum payload scratch area for all query result types. Constants `IO_MAX_QUERY_SIZE` and `IO_MAX_QUERY_ENTRIES` bound per-entry size and total entries. `io_query` is the exported dispatcher; `io_query_ops`, `io_query_zcrx`, and `io_query_scq` fill specific result payloads.

## Control Flow
`io_query` copies an array of user query-header pointers, rejects excessive counts, and processes each entry. `io_handle_query_entry` copies the header, clamps payload size, validates reserved fields, copies in the existing user payload, dispatches by query opcode, writes back the result payload if it fits, sets the result size/status, and advances to the next header.

## Dependencies
Depends on `linux/io_uring/query.h`, core io_uring constants from `io_uring.h`, and zero-copy receive constants from `zcrx.h`.

## Integration Points
`register.c` exposes this both as a ring-bound register opcode and a blind `fd == -1` register path. Userspace query ABI structs are filled in place through user pointers.

## Risks
Risks center on ABI validation: reserved fields must remain zero, unknown query ops must return `-EOPNOTSUPP`, and copy sizes must not exceed the union. Partial result semantics must be stable because userspace may size buffers based on returned `hdr.result`.

## Test/Build Signals
Build validates query ABI struct availability. Runtime tests should cover opcode, ZCRX, and SCQ queries; too-small buffers; invalid reserved fields; excessive entry counts; bad user pointers; and unknown query opcodes.
