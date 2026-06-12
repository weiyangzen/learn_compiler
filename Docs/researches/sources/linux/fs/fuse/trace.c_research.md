# Research: sources/linux/fs/fuse/trace.c

## Purpose
Instantiates FUSE tracepoints by defining `CREATE_TRACE_POINTS` before including `fuse_trace.h`.

## Important APIs and Data Structures
- `CREATE_TRACE_POINTS` causes tracepoint definitions in `fuse_trace.h` to be emitted in this compilation unit.
- Includes `dev_uring_i.h`, `fuse_i.h`, and `fuse_dev_i.h` so tracepoint declarations can reference internal FUSE request, connection, device, and io_uring structures.

## Control Flow
There is no runtime control flow in this file. Its only effect is at compile and link time: it provides the single translation unit that owns the FUSE tracepoint objects.

## Dependencies
Depends on the local FUSE trace header and internal FUSE headers, plus Linux pagemap types referenced by tracepoint fields.

## Integration Points
FUSE implementation files can include trace declarations and call trace events, while this file supplies the backing definitions required by the tracepoint infrastructure.

## Risks
Tracepoint definition files must be unique. Defining `CREATE_TRACE_POINTS` in more than one FUSE compilation unit would produce duplicate symbols, while omitting this file would leave unresolved tracepoint definitions.

## Test and Build Signals
Build/link success is the primary signal. Runtime signals are the presence of FUSE trace events in tracing interfaces when the kernel is built with tracing enabled.
