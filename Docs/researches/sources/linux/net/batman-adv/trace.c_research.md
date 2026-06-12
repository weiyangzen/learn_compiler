# Research: sources/linux/net/batman-adv/trace.c

## Purpose

`trace.c` is the tracepoint instantiation unit for batman-adv. It defines `CREATE_TRACE_POINTS` before including `trace.h`, causing the trace event declarations in the header to emit their storage and registration code in exactly one translation unit.

## Important APIs/data structures

The file has no functions of its own. Its key API action is the `CREATE_TRACE_POINTS` define, followed by inclusion of `trace.h`. The trace event produced by that inclusion is `batadv_dbg`, which is declared in `trace.h`.

## Control flow

There is no runtime control flow in this source file. Build-time preprocessing is the important flow: most tracepoint users include `trace.h` for declarations, while this file includes it with `CREATE_TRACE_POINTS` so the Linux tracepoint machinery generates definitions.

## Dependencies

The only direct dependency is `trace.h`. Through that header, this file depends on Linux tracepoint infrastructure and batman-adv core definitions.

## Integration points

This file integrates the batman-adv debug trace event with the kernel tracing subsystem. Logging helpers that call `trace_batadv_dbg()` depend on this file being compiled into the module so the tracepoint symbol exists.

## Risks

Tracepoint headers must have exactly one definition unit. Removing this file or defining `CREATE_TRACE_POINTS` in more than one source file can produce missing symbols or duplicate definitions. Because the file is tiny, accidental edits usually affect build/link behavior rather than runtime logic.

## Test/build signals

The primary signal is a successful batman-adv build and link with tracing enabled. Runtime tracing can be validated by enabling the `batadv:batadv_dbg` trace event and confirming debug messages carry driver, device, and formatted message fields.
