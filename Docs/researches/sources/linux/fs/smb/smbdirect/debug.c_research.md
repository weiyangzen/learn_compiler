# Research: sources/linux/fs/smb/smbdirect/debug.c

## Purpose
Provides a legacy debug/proc display helper that prints SMB Direct connection state, negotiated parameters, counters, credits, and memory registration state to a `seq_file`.

## Important APIs/data structures
- `smbdirect_connection_legacy_debug_proc_show()` is the single exported function.
- It reads `struct smbdirect_socket`, `struct smbdirect_socket_parameters`, `sc->statistics`, send/receive credit atomics, receive reassembly counters, and MR counters.
- It uses `SMBDIRECT_V1` and `smbdirect_socket_status_string()` for human-readable protocol and status output.

## Control flow
The function returns immediately for a null socket. Otherwise it formats multiple lines into the supplied `seq_file`: protocol/status, receive and send credit configuration, fragmented sizes, keepalive/read-write thresholds, receive buffer counters, reassembly queue counters, current credits, pending sends, and MR resource counts.

## Dependencies
The file depends on `internal.h` for socket definitions and logging/status helpers, and on `<linux/seq_file.h>` for `seq_puts()` and `seq_printf()`.

## Integration points
Upper SMB code can call the exported helper from existing proc/debugfs status paths to preserve historical SMB Direct diagnostics without duplicating field formatting. It is read-only and does not participate in connection state transitions.

## Risks
Most values are read without locking, so output is a live diagnostic snapshot and may be internally inconsistent under concurrent I/O. Atomic counters are safe to read individually, but list-derived counters such as reassembly data and queue length can change while formatting. The function exposes transport configuration and counters but not enough detail to diagnose every RDMA work-request failure.

## Test/build signals
Build signals are the exported symbol and availability of all referenced socket fields. Runtime validation can use a connected socket with active send/receive traffic and a disconnected socket to confirm formatting remains safe and does not dereference null state beyond the initial socket check.
