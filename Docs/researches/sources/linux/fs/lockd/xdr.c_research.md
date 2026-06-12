# Research: sources/linux/fs/lockd/xdr.c

## Purpose
`xdr.c` implements hand-written service-side XDR encoding and decoding for legacy NLM protocol versions. It translates RPC wire data into `struct nlm_args`, `struct nlm_res`, `struct nlm_lock`, and `struct nlm_reboot`, and encodes response objects back to XDR.

## Important APIs/Data Structures
Exported decode routines include `nlmsvc_decode_void()`, `nlmsvc_decode_testargs()`, `nlmsvc_decode_lockargs()`, `nlmsvc_decode_cancargs()`, `nlmsvc_decode_unlockargs()`, `nlmsvc_decode_res()`, `nlmsvc_decode_reboot()`, `nlmsvc_decode_shareargs()`, and `nlmsvc_decode_notify()`. Encode routines are `nlmsvc_encode_void()`, `nlmsvc_encode_testres()`, `nlmsvc_encode_res()`, and `nlmsvc_encode_shareres()`.

Internal helpers include `svcxdr_decode_fhandle()`, `svcxdr_decode_lock()`, `svcxdr_encode_holder()`, and `svcxdr_encode_testrply()`. Offset conversion uses signed 32-bit NLM ranges and clamps outgoing values through `loff_t_to_s32()`.

## Control Flow
Decode functions consume fields in protocol order. TEST decodes cookie, exclusive flag, and lock, then selects read/write lock type. LOCK decodes block/exclusive flags, lock, reclaim flag, state, and defaults `monitor = 1`. CANCEL and UNLOCK decode narrower subsets. SHARE builds a pseudo-lock with `LOCKD_SHARE_SVID`, decodes caller, file handle, owner, mode, and access. SM_NOTIFY decodes monitor name, state, and private bytes.

Encoding writes cookies and statuses. TEST replies encode a holder only when status is denied. SHARE replies include an extra zero sequence field. Void operations do no stream writes.

## Dependencies
This file depends on SUNRPC XDR stream APIs, NFSv2 file-handle size (`NFS2_FHSIZE`), `lockd.h`, `share.h`, and basic helpers from `svcxdr.h`. It relies on `locks_init_lock()` to initialize embedded `struct file_lock` objects before procedure handlers complete VFS fields.

## Integration Points
The legacy procedure table in `svcproc.c` references these functions as `pc_decode` and `pc_encode` callbacks. Bad decode results propagate through `nlmsvc_dispatch()` as `rpc_garbage_args`; bad encode returns `rpc_system_err`. Decoded `nlm_lock` fields feed host lookup, file lookup, and VFS lock setup.

## Risks
The implementation intentionally constrains NLM file handles to exactly `NFS2_FHSIZE`, despite the protocol allowing variable-length opaque handles. NLMv1/v3 ranges are signed 32-bit, so very large VFS ranges are clamped in encoded conflict holders. Decode pointers for strings and owner handles point into the XDR buffer, so lifetime assumptions matter. SHARE mode/access range checks are noted as missing in a comment.

## Test/Build Signals
Build signals are successful linkage from `svcproc.c`. Runtime tests should feed valid and malformed XDR for each legacy procedure, including overlong strings/cookies via `svcxdr.h`, unexpected file-handle lengths, zero-length cookies, signed range boundaries, and denied TEST replies with holder encoding. Dispatch should reject malformed calls cleanly.
