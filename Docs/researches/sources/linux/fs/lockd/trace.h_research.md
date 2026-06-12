# Research: sources/linux/fs/lockd/trace.h

## Purpose
`trace.h` declares lockd trace events for NLM client lock operations. It provides symbolic status formatting and a common event class that records remote address, owner-handle hash, svid, file-handle hash, range, and NLM status.

## Important APIs/Data Structures
Important macros are `TRACE_SYSTEM lockd`, `NLM_STATUS_LIST`, `show_nlm_status()`, `DECLARE_EVENT_CLASS(nlmclnt_lock_event, ...)`, and `DEFINE_NLMCLNT_EVENT(name)`. Events defined from the class are `nlmclnt_test`, `nlmclnt_lock`, `nlmclnt_unlock`, and `nlmclnt_grant`.

The event payload stores hashes rather than full handles: owner handles use `crc32_le()`, file handles use `nfs_fhandle_hash()`, and addresses use `__sockaddr` trace storage.

## Control Flow
At compile time, the header declares enum values for known NLM statuses and builds a symbolic print table. The event class's `TP_fast_assign` hashes request identifiers, copies the socket address, and converts the big-endian NLM status to CPU order. `TP_printk` emits a stable text representation with address, hashes, range, and symbolic status.

## Dependencies
This header depends on Linux tracepoint macros, CRC32 helpers, NFS file-handle helpers, and `lockd.h` for `struct nlm_lock` and status constants. `CONFIG_LOCKD_V4` changes the status list to include NLMv4-specific statuses such as DEADLCK, STALE_FH, FBIG, and FAILED.

## Integration Points
`trace.c` instantiates these declarations. Lockd client-side code can include this header and call the generated `trace_nlmclnt_*()` functions around RPC operations. The symbolic status table aligns trace output with protocol status constants.

## Risks
The trace payload hashes sensitive/large protocol data rather than recording it verbatim; this is good for size and privacy but can collide. Status lists must track protocol constants or trace output will show unknown values. The header's `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` must remain consistent with its location for `define_trace.h`.

## Test/Build Signals
Build signals include successful trace macro expansion under both `CONFIG_LOCKD_V4=y` and disabled. Runtime validation is enabling lockd trace events via tracefs and observing formatted lines for test, lock, unlock, and grant operations with sensible symbolic statuses.
