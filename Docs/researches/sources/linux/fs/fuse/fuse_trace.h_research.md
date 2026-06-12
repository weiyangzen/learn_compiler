# Research: sources/linux/fs/fuse/fuse_trace.h

## Purpose

`fuse_trace.h` defines FUSE tracepoints for request submission and completion. It maps FUSE opcodes to symbolic names for trace output and exposes two trace events, `fuse_request_send` and `fuse_request_end`, to help observe request flow between the kernel and a FUSE server.

## Important APIs and data structures

- `TRACE_SYSTEM fuse` places events under the FUSE tracing subsystem.
- `OPCODES` is a macro table mapping FUSE and CUSE opcode constants to printable strings.
- `TRACE_DEFINE_ENUM()` entries are generated from `OPCODES` so trace tooling can understand enum values.
- `TRACE_EVENT(fuse_request_send)` records connection device ID, request unique ID, opcode, and input length from `struct fuse_req`.
- `TRACE_EVENT(fuse_request_end)` records connection device ID, request unique ID, reply length, and reply error from `struct fuse_req`.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` make the header consumable by `trace/define_trace.h`.

## Control flow

At compile time, the opcode macro table is expanded twice: first to define enum values for tracing metadata, then to provide pairs used by `__print_symbolic()`. Runtime tracing occurs when implementation code calls the generated tracepoint hooks around request send and request completion. The send event reads `req->fm->fc->dev`, `req->in.h.unique`, `req->in.h.opcode`, and `req->in.h.len`; the end event reads `req->out.h.len` and `req->out.h.error`.

## Dependencies

This header depends on Linux tracepoint infrastructure and on `struct fuse_req` layout from the including FUSE implementation context. It also depends on opcode constants from the public FUSE UAPI. It does not include the full FUSE internal header directly, so include order in the tracepoint definition site matters.

## Integration points

- Request queue/transport code can instrument request lifecycle with the generated `trace_fuse_request_send()` and `trace_fuse_request_end()` functions.
- Kernel tracing tools can filter by connection, request unique ID, opcode, reply length, or error.
- The opcode list must track protocol features negotiated and used elsewhere in `dir.c`, `file.c`, `inode.c`, and other FUSE operation files.

## Risks

- If new opcodes are used but not added to `OPCODES`, trace output loses symbolic names and becomes harder to diagnose.
- Tracepoint field reads assume `req`, `req->fm`, and `req->fm->fc` remain valid at the trace call site.
- The trace header pattern is sensitive to include guards and `TRACE_HEADER_MULTI_READ`; incorrect changes can break tracepoint generation.
- Trace events expose device IDs, unique request IDs, opcodes, lengths, and errors, so they are diagnostic but not full payload traces.

## Test/build signals

- Build signals: tracepoint generation should compile with `CREATE_TRACE_POINTS` in the relevant implementation unit and with repeated header inclusion.
- Runtime tracing tests should enable FUSE trace events, perform representative operations such as lookup, read, write, fsync, and release, and verify send/end events pair by unique ID.
- Protocol-evolution tests should check that newly introduced opcodes have symbolic entries in `OPCODES`.
