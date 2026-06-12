# Research: sources/linux/net/wireless/trace.c

## Purpose
`trace.c` instantiates cfg80211 tracepoints by defining `CREATE_TRACE_POINTS` before including `trace.h`.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS` tells the Linux tracepoint header machinery to emit tracepoint definitions rather than only declarations.
- `#ifndef __CHECKER__` excludes tracepoint instantiation for sparse/checker contexts.
- Includes `linux/module.h` and local `trace.h`.

## Control Flow
- There is no runtime control flow in this file. Its effect occurs at compile/link time by generating tracepoint storage and definitions.

## Dependencies
- Depends on `trace.h` for the actual cfg80211 trace event declarations.
- Uses Linux tracing conventions and module infrastructure.

## Integration Points
- Trace calls in files such as `scan.c` reference tracepoints instantiated here, including scan completion, scheduled scan, BSS lookup/return, and inform-BSS traces.
- Build system must include exactly one translation unit that defines `CREATE_TRACE_POINTS` for the cfg80211 trace header.

## Risks
- Defining `CREATE_TRACE_POINTS` in more than one translation unit would cause duplicate definitions.
- Omitting this file from the build would leave tracepoint references unresolved.
- The `__CHECKER__` guard means static analysis does not instantiate tracepoints; checker-only issues in trace definitions may not appear the same way as normal builds.

## Test/Build Signals
- Successful cfg80211 link confirms tracepoint definitions are present once.
- Runtime tracing availability can be observed through kernel tracing facilities for cfg80211 trace events.
