# Research: sources/linux/fs/lockd/clnt4xdr.c

## Purpose
This file provides client-side XDR encoding and decoding for NLM version 4 RPC calls. It translates kernel `nlm_args`, `nlm_res`, `nlm_lock`, and `file_lock` data into the NLMv4 wire format used with NFSv3-sized file handles and 64-bit lock ranges.

## Important APIs/Data Structures
The main externally visible object is `const struct rpc_version nlm_version4`. Internal helpers encode/decode cookies, netobjs, file handles, statuses, holders, caller names, and locks. Procedure metadata is assembled in `nlm4_procedures[]` via the `PROC()` macro with per-procedure argument and reply sizes.

## Control Flow
Encode functions reserve XDR stream space, write the cookie, booleans, lock owner handle, NFS file handle, signed pid, and 64-bit offset/length pairs. Decode functions validate cookies and NLMv4 status enums, then decode conflicting holder data for denied TEST replies. `nlm4_compute_offsets()` converts kernel start/end ranges into protocol start/length, using length zero for EOF. `decode_nlm4_holder()` converts protocol ranges back with `lockd_set_file_lock_range4()`.

## Dependencies
The file depends on SUNRPC client XDR APIs, RPC procedure metadata, NFSv3 file handle sizing from `<uapi/linux/nfs3.h>`, NLM status constants from `lockd.h`/`nlm.h`, and VFS `file_lock` fields.

## Integration Points
`nlm_version4` is referenced by `clntxdr.c` when `CONFIG_LOCKD_V4` is enabled and by host RPC client creation through `nlm_program`. Client procedures in `clntproc.c` populate `nlm_args` and consume `nlm_res` decoded by this file.

## Risks
Wire-size constants must match the actual encoder layout or SUNRPC buffer sizing can fail. Invalid server status values return `-EIO`; `encode_nlm4_stat()` uses `BUG_ON()` for impossible local statuses. Incorrect offset conversion would corrupt byte-range lock semantics, especially EOF locks and overflow cases. Cookie decoding preserves compatibility with servers returning empty cookies.

## Test/Build Signals
Build coverage requires `CONFIG_LOCKD_V4`. Runtime signals include successful NLMv4 TEST/LOCK/CANCEL/UNLOCK/GRANTED RPCs, correct denied-holder decoding for `F_GETLK`, valid 64-bit range handling, and RPC stats indexed by the NLM procedure numbers.
