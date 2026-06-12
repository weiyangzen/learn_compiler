# Research: sources/linux/fs/nfsd/lockd.c

## Purpose
`lockd.c` provides the binding layer between NFSD and lockd/NLM so lockd can open and close files through NFSD without requiring tight client/server module coupling.

## Important APIs/Data Structures
- `nlm_fopen()` converts an NLM filehandle into an NFSD `svc_fh`, performs permission checks, and returns an opened `struct file`.
- `nlm_fclose()` releases files opened by `nlm_fopen()` via `fput()`.
- `nfsd_nlm_ops` is the `struct nlmsvc_binding` passed to lockd.
- `nfsd_lockd_init()` installs NFSD's binding in `nlmsvc_ops`.
- `nfsd_lockd_shutdown()` clears the binding.

## Control Flow
Lockd calls `nlm_fopen()` for a file involved in an NLM lock request. The function initializes a service filehandle from the NFS handle, maps POSIX open flags to NFSD read or write permissions, adds NLM-specific bypass and owner-override flags, and calls `nfsd_open()`. NFS errors are converted to lockd-friendly errno values, including `-EWOULDBLOCK` for delegation conflicts and `-ESTALE` for stale handles.

## Dependencies
- Lockd binding interface from `<linux/lockd/bind.h>`.
- NFSD open and filehandle helpers from `nfsd.h` and `vfs.h`.
- Kernel file reference management.

## Integration Points
- Lockd/NLM uses `nlmsvc_ops` to delegate file open/close to NFSD.
- NFSD server startup/shutdown controls registration through `nfsd_lockd_init()` and `nfsd_lockd_shutdown()`.
- Export options such as `NOAUTHNLM` are honored through `NFSD_MAY_NLM`.

## Risks
- NLM clients may use AUTH_SYS or AUTH_NULL even when NFS uses GSS; the bypass flags are intentional but security-sensitive.
- Delegation conflicts are mapped to retry behavior rather than a hard denial.
- The filehandle copy must respect NFS handle sizing and be released with `fh_put()`.

## Test/Build Signals
- Build with lockd/NFSD enabled.
- Runtime coverage should include NFSv3 locking, stale filehandle lock requests, delegation conflict retry behavior, and server shutdown clearing `nlmsvc_ops`.
