# Research: sources/linux/fs/lockd/svc4proc.c

## Purpose
`svc4proc.c` implements server-side NLM version 4 RPC procedures. It adapts generated NLMv4 XDR structures to lockd's older `nlm_lock`, `nlm_res`, host, file, and blocked-lock machinery, then publishes the NLMv4 procedure table and `nlmsvc_version4` descriptor for `svc.c`.

## Important APIs/Data Structures
The central data structures are wrapper structs such as `nlm4_testargs_wrapper`, `nlm4_lockargs_wrapper`, `nlm4_res_wrapper`, and `nlm4_shareargs_wrapper`. Their generated XDR object is the first field, enforced by `static_assert()`, so SUNRPC can treat the object as an xdrgen type while handlers keep legacy lockd side storage.

Important helper APIs include `nlm4_netobj_to_cookie()`, `nlm4_lock_to_nlm_lock()`, `nlm4svc_lookup_host()`, and `nlm4svc_lookup_file()`. Main handlers include `nlm4svc_proc_test()`, `nlm4svc_proc_lock()`, `nlm4svc_proc_cancel()`, `nlm4svc_proc_unlock()`, `nlm4svc_proc_granted()`, async `_MSG` variants, `nlm4svc_proc_granted_res()`, `nlm4svc_proc_sm_notify()`, `nlm4svc_proc_share()`, `nlm4svc_proc_unshare()`, `nlm4svc_proc_nm_lock()`, and `nlm4svc_proc_free_all()`.

## Control Flow
Synchronous lock operations decode into xdrgen wrappers, copy cookies and NLMv4 file handles into legacy structures, resolve `nlm_host`, open or find an `nlm_file`, populate `struct file_lock`, and call common lock helpers such as `nlmsvc_testlock()`, `nlmsvc_lock()`, `nlmsvc_cancel_blocked()`, or `nlmsvc_unlock()`. Results are converted back into generated response structures, including conflict-holder fields for TEST denials.

Asynchronous `_MSG` operations allocate an `nlm_rqst`, execute the same core operation into `call->a_res`, and send the corresponding `_RES` callback with `nlm_async_reply()`. GRANTED_RES maps a returned netobj cookie back to `struct nlm_cookie` and passes it to `nlmsvc_grant_reply()`. SHARE and UNSHARE synthesize an NLMv4 lock shape from share arguments and call `nlmsvc_share_file()` / `nlmsvc_unshare_file()`.

## Dependencies
This file depends on `lockd.h`, `share.h`, generated `nlm4xdr_gen.h`, SUNRPC service transport context, NSM monitoring through `nsm_monitor()`, and common lockd service helpers from `svclock.c`, `svcsubs.c`, and `svcshare.c`. It also relies on VFS lock types (`F_RDLCK`, `F_WRLCK`, `F_UNLCK`) and NFS handle limits (`NFS_MAXFHSIZE`).

## Integration Points
`nlm4svc_procedures[24]` maps procedure numbers to handlers, xdrgen decode/encode functions, wrapper sizes, result sizes, and names. `nlmsvc_version4` exposes this table to the top-level NLM program. Handler status values are NLMv4 wire statuses where possible, while internal statuses like `nlm__int__drop_reply` and `nlm__int__deadlock` are translated into RPC drop or NLMv4 deadlock responses.

## Risks
The wrappers depend on xdrgen fields staying at offset zero; future layout changes would break RPC dispatch assumptions. Range conversion is sensitive: `nlm4svc_lookup_file()` rejects offsets beyond `OFFSET_MAX` and returns `nlm4_fbig`. Host references, lockowners, and file references are acquired independently and must be released on all exit paths. Callback functions take ownership of host references, so double-release or leak bugs would be easy if call flow changes.

## Test/Build Signals
Build requires `CONFIG_LOCKD_V4` and generated `nlm4xdr_gen.h`/decode symbols. Runtime validation should exercise NLMv4 TEST, LOCK, CANCEL, UNLOCK, SHARE, UNSHARE, NM_LOCK, FREE_ALL, SM_NOTIFY, and GRANTED_RES paths, including grace-period rejection and reclaim behavior. Useful signals include correct `nlmsvc_version4.vs_xdrsize`, non-dropping synchronous replies, and callback completion through `_MSG`/`_RES` procedures.
