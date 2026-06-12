# Research: sources/linux/fs/lockd/xdr.h

## Purpose
`xdr.h` defines the legacy lockd/NLM XDR-facing data model and declares the service-side XDR routines implemented in `xdr.c`. It is the shared contract between NLM procedure dispatch, XDR translation, and common lockd lock helpers.

## Important APIs/Data Structures
Important constants include `SM_MAXSTRLEN`, `SM_PRIV_SIZE`, `NLM_MAXCOOKIELEN`, `NLM_MAXSTRLEN`, and big-endian status aliases such as `nlm_granted`, `nlm_lck_denied`, `nlm_lck_denied_nolocks`, `nlm_lck_blocked`, and `nlm_lck_denied_grace_period`.

Core structures are `struct nsm_private`, `struct nlm_lock`, `struct nlm_cookie`, `struct nlm_args`, `struct nlm_res`, and `struct nlm_reboot`. `struct nlm_lock` embeds both protocol fields (caller, file handle, owner handle, svid, offset/length) and a VFS `struct file_lock`.

## Control Flow
This header has no runtime control flow. It establishes the memory layout consumed by procedure handlers and XDR routines. Dispatch code allocates these structures per RPC request using the `vs_xdrsize` union in `svcproc.c`, decoders populate them, handlers mutate status/lock fields, and encoders serialize response portions.

## Dependencies
The header depends on Linux VFS and file lock types (`linux/fs.h`, `linux/filelock.h`), NFS file handles (`linux/nfs.h`), and SUNRPC XDR declarations. It forward-declares `struct svc_rqst` for decode/encode function prototypes.

## Integration Points
`svcproc.c` uses `struct nlm_args` and `struct nlm_res` in its procedure table and handlers. `svclock.c` operates on the embedded `struct file_lock` and protocol cookie. `svcsubs.c` uses `nlm_lock.fh` for file lookup. `svcshare.c` consumes owner handles from `nlm_lock.oh`. NSM notify handlers use `struct nlm_reboot`.

## Risks
The comment on cookies notes protocol cookies can be much larger than Linux accepts; interoperability depends on the chosen 32-byte cap. Because `nlm_lock` mixes wire pointers and kernel lock state, initialization order is important: decoders initialize basic fields, but service helpers must finish `flc_file`, `flc_owner`, `fl_lmops`, and related fields before VFS calls. Big-endian status macros must be used consistently to avoid byte-order bugs.

## Test/Build Signals
Build signals are type compatibility across `xdr.c`, `svcproc.c`, `svclock.c`, and `svcsubs.c`. Tests should validate that decoded arguments fit these structures, that cookies and reboot private data preserve bytes, and that status constants compare correctly as `__be32` values in handlers.
