# Research: sources/linux/fs/smb/client/trace.h

## Purpose
This header defines the CIFS/SMB client tracepoint surface. It provides trace event classes and concrete events for SMB3 read/write, open, close, lease, lock, ioctl, connection, session, tcon, credit, MID, reconnect, shutdown, Kerberos, and error paths.

## Important APIs/Data Structures
- Trace enum lists: `smb_eio_traces`, `smb3_rw_credits_traces`, and `smb3_tcon_ref_traces`, with `TRACE_DEFINE_ENUM` registration and string tables.
- Event classes such as `smb3_rw_err_class`, `smb3_rw_done_class`, `smb3_cmd_err_class`, `smb3_cmd_done_class`, `smb3_mid_class`, `smb3_tcon_class`, `smb3_open_*`, `smb3_lease_*`, `smb3_connect_*`, `smb3_credit_class`, and many others.
- Concrete tracepoints include generated `DEFINE_EVENT` families plus standalone events such as `smb3_lock_conflict`, `smb3_open_cached`, `smb3_close_cached`, `smb3_kerberos_auth`, `smb3_tcon_ref`, `smb3_rw_credits`, and `smb3_eio`.
- The include tail sets `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace`, then includes `<trace/define_trace.h>`.

## Control Flow
There is no SMB runtime control flow in this header. The tracepoint macros expand at build time into trace event declarations and definitions. At runtime, call sites invoke generated `trace_smb3_*` or `trace_cifs_*` functions, which capture fields declared in the relevant `TP_STRUCT__entry`, assign them in `TP_fast_assign`, and format them through `TP_printk`.

## Dependencies
The header depends on Linux tracepoint infrastructure, `TRACE_SYSTEM cifs`, and SMB client data types included by call sites before trace invocation. It uses kernel format helpers for inode numbers, FIDs, tree IDs, session IDs, command IDs, credits, status codes, hostnames, and path names.

## Integration Points
Transport and higher-level SMB client code call these tracepoints to make request/response behavior visible through ftrace/perf/tracefs. `transport.c` uses events for slow responses, partial-send reconnects, credit waits/timeouts, insufficient credits, and MID state errors. Error wrapper helpers elsewhere can map `smb_eio_trace` values to `smb3_eio` events.

## Risks
- Tracepoint field layouts and format strings become user-visible diagnostics; renaming or reshaping events can break scripts.
- String capture must use safe tracepoint string helpers because source strings can have transient lifetimes.
- Event proliferation can add maintenance cost and compile-time coupling to internal SMB structures.
- Incorrect enum/string-table alignment would make trace output misleading even if behavior is correct.

## Test/Build Signals
Build signals include successful trace generation by `<trace/define_trace.h>` and no duplicate enum definition issues. Runtime signals include enabling CIFS trace events under tracefs, exercising reads, writes, opens, closes, credit waits, reconnects, sessions, and ACL/ioctl paths, then verifying event payloads include the expected command, MID, TID, SID, FID, credit, status, and path data.
