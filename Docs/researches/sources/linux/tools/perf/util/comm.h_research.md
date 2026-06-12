# Research: sources/linux/tools/perf/util/comm.h

## Purpose
Declares perf's `comm` object, which represents a process/thread command name over a timestamp range.

## Important APIs/data structures
Defines `struct comm` with interned `comm_str`, start timestamp, list node, exec flag, and tool-private union. Declares construction, override, string access, and free helpers.

## Control flow
The header has no logic. Ownership is explicit: `comm__new` returns an allocated object, `comm__override` swaps interned strings, and `comm__free` releases it.

## Dependencies
Includes Linux list/types and bool; forward declares the internal `comm_str`.

## Integration points
Used by thread maps and event processing code that track command-name changes through time.

## Risks
`comm__str` assumes `comm` and its interned string are valid. Consumers must not directly manage `comm_str` lifetime.

## Test/build signals
Compilation validates users only need the opaque string type. Runtime behavior is covered in `comm.c`.
