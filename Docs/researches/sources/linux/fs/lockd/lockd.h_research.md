# Research: sources/linux/fs/lockd/lockd.h

## Purpose
This header is the central internal interface for lockd. It defines debug flags, NLM status aliases, core host/monitor/request/file/block structures, global variables, client/server function prototypes, helper routines, and protocol range conversion.

## Important APIs/Data Structures
Core structures are `struct nlm_host`, `struct nsm_handle`, `struct nlm_lockowner`, `struct nlm_wait`, `struct nlm_rqst`, `struct nlm_file`, and `struct nlm_block`. It declares `nlm_program`, NLM service versions, timeout/grace globals, client APIs, host cache APIs, NSM APIs, server lock/file APIs, and inline helpers for privileged requester validation, lock comparison, file access, and NLMv4 range conversion.

## Control Flow
The header does not run control flow itself, but it defines the contracts that control flow in the C files follows: hosts are refcounted and tied to NSM handles; client calls are represented by refcounted `nlm_rqst`; server blocks are kref-managed; host reboot increments state and drives reclaim; request privilege checks require loopback plus privileged source ports.

## Dependencies
It depends on exportfs, socket address types, IPv6 helpers, VFS file locking, credentials/refcount/kref primitives, UTS nodename sizing, public lockd bind structures, lockd XDR structures, SUNRPC debug/service APIs, and `nlm.h` procedure/status definitions.

## Integration Points
Every lockd implementation file includes or relies on this header. NFS client code uses the exported client functions. NLM server code uses server-side lock and file prototypes. `host.c`, `mon.c`, `clntproc.c`, `clntlock.c`, and XDR files all share the structures declared here.

## Risks
Because this is a shared contract header, changing structure fields or helper semantics has broad ABI-within-kernel impact. The privileged requester helper accepts only local privileged-port callers and must remain aligned with lockd security assumptions. `lockd_set_file_lock_range4()` handles overflow and EOF semantics; errors there would affect every NLMv4 decoded lock range.

## Test/Build Signals
Build signals include all lockd objects compiling across IPv6, `CONFIG_LOCKD_V4`, and SUNRPC debug variants. Runtime signals include stable host/request reference lifetimes, correct NLM status translation by version handlers, valid privileged-request filtering, and correct lock range comparisons.
