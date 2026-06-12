# Research: sources/linux/fs/lockd/svcproc.c

## Purpose
`svcproc.c` implements server-side NLM versions 1 and 3 RPC procedures. It is the legacy counterpart to `svc4proc.c`, using hand-written `struct nlm_args` and `struct nlm_res` XDR objects and common lockd helper functions to process TEST, LOCK, CANCEL, UNLOCK, GRANTED, SHARE, UNSHARE, NM_LOCK, FREE_ALL, and NSM notification operations.

## Important APIs/Data Structures
The important published objects are `nlmsvc_version1` and `nlmsvc_version3`, each with its call counters, dispatch callback, procedure table, and XDR storage size. The procedure table `nlmsvc_procedures[24]` maps NLM procedure numbers to decode/encode functions from `xdr.c`, handler functions in this file, argument/result sizes, and XDR result bounds.

Key helpers are `cast_status()`, `nlmsvc_retrieve_args()`, `nlmsvc_callback()`, and `nlmsvc_release_call()`. `nlmsvc_retrieve_args()` performs the common host lookup, optional NSM monitoring, `nlm_lookup_file()`, and VFS `file_lock` setup, including `fl_lmops = &nlmsvc_lock_operations`.

## Control Flow
Each synchronous procedure copies the cookie to the response, calls `nlmsvc_retrieve_args()` when a host/file is needed, invokes the common lock engine, releases lockowner/host/file references, and returns either `rpc_success` or `rpc_drop_reply`. TEST calls `nlmsvc_testlock()`, LOCK calls `nlmsvc_lock()`, CANCEL calls `nlmsvc_cancel_blocked()`, and UNLOCK calls `nlmsvc_unlock()`.

Async `_MSG` variants call `nlmsvc_callback()`, which resolves the caller host, allocates an `nlm_rqst`, executes the synchronous inner helper into `call->a_res`, and sends an async reply procedure such as `NLMPROC_LOCK_RES`. SHARE/UNSHARE route through `nlmsvc_share_file()` and `nlmsvc_unshare_file()`. `nlmsvc_proc_granted_res()` feeds client GRANTED_RES statuses to `nlmsvc_grant_reply()`.

## Dependencies
This file depends on `lockd.h`, `share.h`, SUNRPC transport context, NSM monitoring, VFS lock types, and XDR routines from `xdr.c`. It calls shared lock/file/share helpers from `svclock.c`, `svcsubs.c`, and `svcshare.c`. `CONFIG_LOCKD_V4` affects `cast_status()` behavior because older protocols cannot represent all v4/internal statuses.

## Integration Points
`nlmsvc_version1` exposes only procedure numbers 0 through 16, while `nlmsvc_version3` exposes all 24 legacy table slots. Both versions use the `nlmsvc_dispatch()` function from `svc.c`. The status mapping in `cast_status()` is an integration boundary between richer internal lockd outcomes and narrower NLMv1/v3 wire statuses.

## Risks
NLMv1/v3 status compatibility is lossy: deadlock, stale filehandle, and failed errors can be collapsed to denied or no-locks depending on config. The callback path sends callbacks before the original reply, as noted in comments, which can expose client compatibility edge cases. `nlmsvc_retrieve_args()` assumes `nlmsvc_ops` is installed for server file operations, and failure paths must release partially acquired host references.

## Test/Build Signals
Build signals include valid `nlmsvc_version1`/`nlmsvc_version3` references from `svc.c` and successful linkage of legacy XDR routines. Runtime coverage should include NLMv1 NULL/TEST/LOCK/UNLOCK and NLMv3 SHARE/UNSHARE/NM_LOCK/FREE_ALL, plus SM_NOTIFY rejection from unprivileged callers. Good signals are correct call counters, no leaked `nlm_rqst` references on async reply failure, and expected grace-period denials.
